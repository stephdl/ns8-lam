# User guide

**English** · [Français](fr/user-guide.md) · [Español](es/user-guide.md) · [Italiano](it/user-guide.md) · [Deutsch](de/user-guide.md)

This guide is for the people who manage the accounts of the company in LAM: create users and
groups, reset a password, disable an account. Your administrator gives you the address, like
`https://lam.example.org/`, and adds your account to the list of LAM users.

The other users of the domain cannot log in to LAM. They cannot change their own password here.

The menu names below come from the LAM web interface. For more, see the
[LAM manual](https://www.ldap-account-manager.org/lamcms/documentation).

## Log in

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

Open the address. Pick your name in the list, then type the password of your domain account.

LAM works on the directory as you. You can only change what the directory lets your account
change. If a save fails with a permission error, ask your administrator.

## Users

Open the **Users** tab. It lists the accounts of the domain.

To create a user, click **New user**. Fill in the fields, set a password, then click **Save**.

To change a user, click its name, change the fields, then **Save**.

To reset a password, open the user, then use **Set password**. Tell the user the new password
in a safe way.

To delete a user, select it in the list, then **Delete selected users**. This cannot be undone.

## Groups

Open the **Groups** tab. Create, change or delete a group the same way. To add a user to a group,
open the group, then add the user to its members. You can also do it from the user.

## Computers

On an Active Directory domain, the **Hosts** tab lists the computers joined to the domain.

## Before you change many accounts

LAM writes directly to the user domain. Every application of the company that uses the domain
sees the change at once: mail, files, chat. A wrong change can lock people out. Ask your
administrator for a backup of the domain before large changes.

## Log out

Click **Logout** at the top right. Close the browser on a shared computer.
