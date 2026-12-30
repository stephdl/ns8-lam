# ns8-lam

[English](README.md) · [Français](README.fr.md) · **Español** · [Italiano](README.it.md) · [Deutsch](README.de.md)

[LDAP Account Manager](https://www.ldap-account-manager.org/) (LAM) para
[NethServer 8](https://github.com/NethServer/ns8-core). Gestione desde una página web los
usuarios, los grupos y, en Active Directory, los equipos de un dominio de usuarios de NS8.

```mermaid
flowchart LR
    B[Browser] -- "https://host/" --> T["Traefik :443"]
    subgraph NS8["NS8 node"]
        T --> L["lam container<br/>web interface"]
        L -- "LDAP, as the<br/>logged in admin" --> P["LDAP proxy<br/>of the node"]
        P --> D[("NS8 user domain<br/>OpenLDAP or Samba AD")]
    end
```

El módulo ejecuta la imagen oficial de LAM. Traefik la publica en su propio nombre de host. LAM
se conecta a un dominio de usuarios del clúster, a través del proxy LDAP del nodo.

Las personas que gestionan cuentas inician sesión con su propia cuenta del dominio. Solo los
usuarios que usted indique en los ajustes pueden iniciar sesión, y solo pueden hacer lo que el
directorio permite a su cuenta.

> [!CAUTION]
> LAM escribe directamente en el dominio de usuarios. Un error ahí afecta a todas las
> aplicaciones que usan el dominio. Haga una copia de seguridad del dominio antes de cambios
> importantes.

## Documentación

- [Guía del administrador](docs/es/admin-guide.md): para el administrador de NS8. Instalación,
  ajustes, las dos contraseñas de LAM, copia de seguridad, resolución de problemas.
- [Guía del usuario](docs/es/user-guide.md): para las personas que gestionan cuentas. Iniciar
  sesión, crear usuarios y grupos, restablecer una contraseña.
- [Arquitectura](docs/es/architecture.md): contenedor, cómo se escribe y se conserva la
  configuración de LAM, LDAP, copia de seguridad y acciones.

## Inicio rápido

El módulo necesita NethServer 8 core 3.20.1 o posterior, y un dominio de usuarios en el clúster.

```sh
add-module ghcr.io/stephdl/lam:latest 1
```

La salida del comando devuelve el nombre de la instancia, por ejemplo `lam1`. Después, rellene la
página Configuración, o bien:

```sh
api-cli run module/lam1/configure-module --data '{"host": "lam.example.org", "lets_encrypt": false, "http2https": true, "ldap_domain": "example.org", "ldap_admin_users": "administrator"}'
```

Let's Encrypt necesita que `host` sea un nombre de dominio público válido que apunte al nodo.

Abra `https://lam.example.org/` y cambie las dos contraseñas predeterminadas de LAM, ambas `lam`.
La página Configuración avisa mientras sigan en uso. Consulte la guía del administrador.

## Limitaciones conocidas

- Un dominio de usuarios por instancia.
- LAM busca los usuarios administradores de la lista solo en `ou=People` en OpenLDAP y en
  `CN=Users` en Active Directory.
- Cambiar el dominio de usuarios restablece los ajustes de LAM, excepto sus dos contraseñas.
- La edición gratuita de LAM no tiene autoservicio: los usuarios del dominio no pueden cambiar
  aquí su propia contraseña.

## Pruebas

Las pruebas Robot Framework de [tests/](tests/) instalan un dominio de usuarios OpenLDAP con un
usuario, instalan el módulo, lo configuran con ese usuario como administrador de LAM, vuelven a
leer los ajustes y comprueban que Traefik sirve la página de inicio de sesión de LAM. Después
eliminan el módulo y el dominio.

La CI las ejecuta en una máquina virtual QEMU después de cada construcción de imagen, con el
workflow compartido de
[ns8-github-actions](https://github.com/NethServer/ns8-github-actions). Para ejecutarlas a mano,
instale el ejecutor una sola vez:

```sh
curl -o /tmp/run-ns8-tests https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh
install -m 0755 -Z /tmp/run-ns8-tests ~/.local/bin
```

Después, desde este directorio:

```sh
run-ns8-tests <leader address> ghcr.io/stephdl/lam:latest
```

Añada `RUN_UI_TESTS=true` para tomar además capturas de pantalla de las páginas del módulo.

## Traducciones

La interfaz está traducida al inglés, francés, italiano, alemán, español, portugués, portugués de
Brasil, euskera y árabe, en `ui/public/i18n/<lang>/translation.json`. Este README y las páginas
de `docs/` están traducidos al francés, español, italiano y alemán, en `README.<lang>.md` y
`docs/<lang>/`.
