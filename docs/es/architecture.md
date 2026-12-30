# Arquitectura

[English](../architecture.md) · [Français](../fr/architecture.md) · **Español** · [Italiano](../it/architecture.md) · [Deutsch](../de/architecture.md)

Cómo funciona ns8-lam por dentro. Para el uso diario del módulo, consulte la
[guía del administrador](admin-guide.md).

## Red

```mermaid
flowchart LR
    B[Browser]
    subgraph NS8["NS8 node"]
        T["Traefik :443"]
        subgraph C["rootless container lam, slirp4netns"]
            L["LAM<br/>Apache :80"]
        end
        P["LDAP proxy<br/>accountprovider = 10.0.2.2"]
        D[("user domain<br/>OpenLDAP or Samba AD")]
    end
    B -- "https://host/" --> T -- "127.0.0.1:TCP_PORT" --> L
    L -- "ldap://accountprovider:PORT<br/>no TLS, inside the node" --> P --> D
```

El núcleo asigna un puerto TCP. El contenedor publica LAM con él en `127.0.0.1` del nodo, detrás
de Traefik. No hay nada más abierto.

El contenedor usa slirp4netns con `allow_host_loopback`: el loopback del nodo es `10.0.2.2` en su
interior. El nombre `accountprovider` apunta a él, así que LAM alcanza el proxy LDAP del nodo. El
puerto procede de los ajustes del dominio de usuarios.

## Componentes

Un contenedor, `lam`, a partir de la imagen oficial `ghcr.io/ldapaccountmanager/lam`, fijada en
`build-images.sh`. El módulo lo arranca con `LAM_SKIP_PRECONFIGURE=true`: el módulo escribe él
mismo la configuración de LAM.

| Volumen o archivo | Contiene |
| --- | --- |
| volumen `config` | `/var/lib/ldap-account-manager/config`, el perfil de servidor `lam.conf` |
| volumen `etc` | `/etc/ldap-account-manager`, los ajustes generales `config.cfg` |
| `state/lam-config/` | la copia de ambos archivos que el módulo conserva y restaura |
| `state/discovery_ldap.env` | host, puerto, base, esquema y ajustes de bind del dominio de usuarios |
| `templates/` | el primer `config.cfg`, y `lam.conf` para OpenLDAP o para AD |

## Cómo se escribe y se conserva la configuración de LAM

LAM reescribe sus propios archivos cuando alguien guarda en su interfaz web. El módulo conserva
una copia en `state/lam-config/` y la vuelve a escribir en cada arranque.

```mermaid
flowchart TD
    A["discover-ldap<br/>reads the user domain"] --> B{"lam-config/lam.conf<br/>exists?"}
    B -- no --> C["write config.cfg and lam.conf<br/>from the templates"]
    B -- yes --> D["update server URL,<br/>TLS off, admin list"]
    C --> E["start the container"]
    D --> E
    E --> F["wait for LAM to create its files"]
    F --> G["copy lam-config into the container"]
    G --> H(["LAM runs"])
    H -- "stop" --> I["copy the files out<br/>to lam-config"]
    I --> J["keep the two password hashes<br/>in the module environment"]
```

En cada arranque, `discover-ldap` escribe `discovery_ldap.env` a partir del dominio de usuarios.
Si falta el dominio, como durante una restauración, escribe un marcador que no apunta a ningún
sitio.

Después `write-ldap-conf` escribe o actualiza los archivos. Construye los DN de administrador a
partir de `ldap_admin_users`:

| Esquema | DN de administrador | Filtro de inicio de sesión | Tipos de cuenta |
| --- | --- | --- | --- |
| `rfc2307`, OpenLDAP | `uid=<user>,ou=People,<base>` | `uid=%USER%` | usuarios, grupos |
| `ad`, Samba AD | `CN=<user>,CN=Users,<base>` | `sAMAccountName=%USER%` | usuarios, grupos, equipos |

El perfil de servidor usa el método de inicio de sesión `list`: la página de inicio de sesión
enumera los DN de administrador. Ambas plantillas usan el DN base del dominio como sufijo para
todos los tipos de cuenta.

Al detenerse, el módulo copia los archivos fuera del contenedor y después `preserve-passwords`
guarda en el entorno del módulo los hashes de la contraseña de los ajustes generales y de la
contraseña del perfil de servidor. Un `lam.conf` nuevo los reutiliza, así que un cambio de dominio
de usuarios conserva las contraseñas. Sin ningún hash guardado, las plantillas usan el hash de
`lam`. `get-configuration` indica `is_default_password` cuando uno de los archivos aún contiene
ese hash.

Un cambio de `ldap_domain` detiene LAM y elimina ambos archivos, así que el siguiente arranque los
escribe de nuevo a partir de las plantillas.

## Eventos

`user-domain-changed` reinicia LAM cuando el evento nombra su dominio de usuarios y procede de su
nodo. El reinicio vuelve a leer los ajustes del dominio.

## Copia de seguridad y restauración

```mermaid
flowchart LR
    subgraph Before["Before the backup"]
        DS["module-dump-state<br/>copies lam.conf and config.cfg<br/>out of the container"]
    end
    DS --> R[("Restic backup")]
    V1[("volume config")] --> R
    V2[("volume etc")] --> R
    S[("state/lam-config")] --> R
```

La copia contiene los volúmenes `config` y `etc` y `state/lam-config`. No hay ninguna cuenta en
ella: las cuentas están en el dominio de usuarios.

`restore-module` copia los ajustes de vuelta, define la ruta de Traefik y después arranca LAM. La
ruta se define a propósito con Let's Encrypt y la redirección de HTTP a HTTPS desactivados: el
nombre de host puede no apuntar todavía al nodo nuevo.

## Actualización

`update-module.d` ejecuta `40migrate_config_file`, que elimina una configuración que siga en el
formato YAML de versiones antiguas de LAM, y después `80restart_services`, que reinicia LAM.

## Acciones

| Acción | Qué hace |
| --- | --- |
| `create-module` | define una licencia de LAM vacía |
| `configure-module` | valida el host, vincula el dominio de usuarios, escribe los ajustes, define la ruta, reinicia LAM |
| `get-configuration` | lee los ajustes, enumera los dominios de usuarios, comprueba las contraseñas predeterminadas |
| `restore-module` | copia los ajustes, define la ruta, arranca LAM |
| `destroy-module` | elimina la ruta de Traefik |
