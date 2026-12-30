# Guía del usuario

[English](../user-guide.md) · [Français](../fr/user-guide.md) · **Español** · [Italiano](../it/user-guide.md) · [Deutsch](../de/user-guide.md)

Esta guía es para las personas que gestionan las cuentas de la empresa en LAM: crear usuarios y
grupos, restablecer una contraseña, desactivar una cuenta. Su administrador le da la dirección,
como `https://lam.example.org/`, y añade su cuenta a la lista de usuarios de LAM.

Los demás usuarios del dominio no pueden iniciar sesión en LAM. No pueden cambiar aquí su propia
contraseña.

Los nombres de menú siguientes proceden de la interfaz web de LAM. Para saber más, consulte el
[manual de LAM](https://www.ldap-account-manager.org/lamcms/documentation).

## Iniciar sesión

```mermaid
sequenceDiagram
    participant Y as You
    participant L as LAM
    participant D as User domain
    Y->>L: pick your name, type your password
    L->>D: log in as you
    D-->>L: ok
    L-->>Y: account lists
    Y->>L: change an account
    L->>D: write, with your rights
```

Abra la dirección. Elija su nombre en la lista y escriba la contraseña de su cuenta del dominio.

LAM trabaja en el directorio en su nombre. Solo puede cambiar lo que el directorio permite cambiar
a su cuenta. Si al guardar aparece un error de permisos, consulte a su administrador.

## Usuarios

Abra la pestaña **Usuarios**. Enumera las cuentas del dominio.

Para crear un usuario, haga clic en **Nuevo usuario**. Rellene los campos, defina una contraseña y
haga clic en **Guardar**.

Para cambiar un usuario, haga clic en su nombre, cambie los campos y haga clic en **Guardar**.

Para restablecer una contraseña, abra el usuario y use **Establecer contraseña**. Comunique la
contraseña nueva al usuario de forma segura.

Para eliminar un usuario, selecciónelo en la lista y haga clic en **Eliminar los usuarios
seleccionados**. Esto no se puede deshacer.

## Grupos

Abra la pestaña **Grupos**. Cree, cambie o elimine un grupo del mismo modo. Para añadir un usuario
a un grupo, abra el grupo y añada el usuario a sus miembros. También puede hacerlo desde el
usuario.

## Equipos

En un dominio Active Directory, la pestaña **Equipos** enumera los equipos unidos al dominio.

## Antes de cambiar muchas cuentas

LAM escribe directamente en el dominio de usuarios. Todas las aplicaciones de la empresa que usan
el dominio ven el cambio al instante: correo, archivos, chat. Un cambio erróneo puede dejar
personas sin acceso. Pida a su administrador una copia de seguridad del dominio antes de cambios
importantes.

## Cerrar sesión

Haga clic en **Cerrar sesión**, arriba a la derecha. Cierre el navegador en un ordenador
compartido.
