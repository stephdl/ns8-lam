# Guía del administrador

[English](../admin-guide.md) · [Français](../fr/admin-guide.md) · **Español** · [Italiano](../it/admin-guide.md) · [Deutsch](../de/admin-guide.md)

Esta guía es para el administrador de NS8 que gestiona el módulo. Las personas que gestionan
cuentas en LAM tienen su propia [guía del usuario](user-guide.md). El funcionamiento interno del
módulo se describe en [arquitectura](architecture.md).

Los ejemplos usan la instancia `lam1`.

## Instalación

El módulo necesita NethServer 8 core 3.20.1 o posterior. Cree primero el dominio de usuarios: sin
él, LAM no tiene nada que gestionar.

```sh
add-module ghcr.io/stephdl/lam:latest 1
```

La salida del comando devuelve el nombre de la instancia, por ejemplo `lam1`.

## Páginas del módulo

**Estado** muestra los servicios, la imagen y los volúmenes, con un botón para abrir LAM.

**Configuración** contiene el nombre de host, Let's Encrypt, la redirección de HTTP a HTTPS, el
dominio de usuarios y la lista de usuarios autorizados a iniciar sesión en LAM. Avisa mientras las
contraseñas predeterminadas de LAM estén en uso.

## Configuración

Rellene la página Configuración, o ejecute `configure-module`:

```sh
api-cli run module/lam1/configure-module --data - <<EOF
{
  "host": "lam.example.org",
  "lets_encrypt": true,
  "http2https": true,
  "ldap_domain": "example.org",
  "ldap_admin_users": "administrator,john"
}
EOF
```

Lea los ajustes con `api-cli run module/lam1/get-configuration`. También enumera los dominios de
usuarios del clúster, y dice si alguna contraseña predeterminada de LAM sigue en uso.

Todos los campos son obligatorios.

- `host`: nombre de host de LAM, con al menos un punto. No debe usarlo ninguna otra ruta de
  Traefik.
- `lets_encrypt`: solicitar un certificado Let's Encrypt (true/false). Necesita un nombre público
  que apunte al nodo.
- `http2https`: redirigir HTTP a HTTPS (true/false).
- `ldap_domain`: el dominio de usuarios que se gestiona, OpenLDAP o Samba Active Directory.
- `ldap_admin_users`: los usuarios de ese dominio autorizados a iniciar sesión en LAM, separados
  por comas. La página Configuración admite un usuario por línea.

Guardar los ajustes reinicia LAM. Deja de estar disponible unos segundos.

### Quién puede iniciar sesión

LAM muestra los usuarios indicados en una lista en su página de inicio de sesión. Cada uno inicia
sesión con la contraseña de su cuenta del dominio. LAM trabaja entonces en el directorio con esa
cuenta: un usuario solo puede cambiar lo que el directorio le permite cambiar. En Active
Directory, concédales permisos de escritura, por ejemplo mediante el grupo Domain Admins.

El módulo busca los usuarios indicados aquí:

| Dominio de usuarios | Entrada de un usuario indicado |
| --- | --- |
| OpenLDAP | `uid=<user>,ou=People,<base>` |
| Active Directory | `CN=<user>,CN=Users,<base>` |

En Active Directory, `CN` es el nombre completo de la cuenta, no siempre su nombre de inicio de
sesión. Un usuario cuya entrada está en otro sitio no aparece en la lista.

### Cambiar el dominio de usuarios

Cambiar `ldap_domain` escribe una nueva configuración de LAM para el nuevo dominio. Los ajustes
que haya hecho en la interfaz web de LAM se pierden. Las dos contraseñas de LAM se conservan.

## Las dos contraseñas de LAM

LAM tiene dos contraseñas propias, independientes de las cuentas del dominio. Ambas son `lam` al
principio.

| Contraseña | Protege |
| --- | --- |
| Ajustes generales | la configuración principal de LAM, en **Configuración de LAM > Editar los ajustes generales** |
| Perfil de servidor | el perfil `lam` que se conecta al dominio, en **Configuración de LAM > Editar perfiles del servidor** |

Cambie ambas justo después de la instalación, desde la página de inicio de sesión de LAM.
Cualquiera que llegue a la página y conozca `lam` puede cambiar cómo se conecta LAM a su dominio.
La página Configuración del módulo avisa mientras una de ellas siga siendo `lam`.

El módulo conserva ambas contraseñas tras reinicios, actualizaciones, un cambio de dominio de
usuarios y una restauración.

## Copia de seguridad y restauración

La copia de seguridad contiene la configuración de LAM: los ajustes generales, el perfil de
servidor y los hashes de las dos contraseñas de LAM. No contiene ninguna cuenta: las cuentas están
en el dominio de usuarios, que tiene su propia copia de seguridad.

Una restauración recupera los ajustes y la configuración de LAM. Desactiva Let's Encrypt y la
redirección de HTTP a HTTPS, ya que el nombre de host puede no apuntar todavía al nodo nuevo.
Vuelva a activarlos en Configuración cuando apunte a él.

Si el dominio de usuarios no está en el clúster en el momento de la restauración, LAM arranca pero
no puede alcanzar ningún directorio. Cuando el dominio vuelva, guarde de nuevo los ajustes.

Una restauración, una clonación y un traslado desactivan Let's Encrypt, porque el DNS puede
seguir apuntando al nodo antiguo. Actívelo de nuevo en Configuración cuando el nombre de host
apunte al nuevo.

## Actualización

Una actualización reinicia LAM con la imagen nueva. La configuración de LAM y las dos contraseñas
se mantienen.

## Desinstalación

```sh
remove-module --no-preserve lam1
```

La ruta de Traefik desaparece con él. El dominio de usuarios y sus cuentas se conservan.

## Resolución de problemas

Lea los registros del módulo en la interfaz de NS8, o en el nodo, como root:

```sh
journalctl _UID=$(id -u lam1) -f
```

Muestre el entorno del módulo:

```sh
runagent -m lam1 env
```

Un usuario no aparece en la lista de inicio de sesión de LAM: compruebe la ortografía en
`ldap_admin_users` y después que la entrada esté en `ou=People` o `CN=Users`, como en la tabla
anterior.

Un usuario inicia sesión pero no puede guardar un cambio: la cuenta del dominio no tiene permisos
de escritura.

LAM muestra un error de conexión después de que el dominio de usuarios se haya movido o haya
cambiado su contraseña: guarde de nuevo los ajustes. LAM vuelve a leer entonces los ajustes del
dominio.
