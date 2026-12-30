# Admin guide

**English** · [Français](fr/admin-guide.md) · [Español](es/admin-guide.md) · [Italiano](it/admin-guide.md) · [Deutsch](de/admin-guide.md)

This guide is for the NS8 administrator who runs the module. The people who manage accounts in
LAM have their own [user guide](user-guide.md). How the module works inside is in
[architecture](architecture.md).

The examples use the instance `lam1`.

## Install

The module needs NethServer 8 core 3.20.1 or later. Create the user domain first: LAM has nothing
to manage without one.

```sh
add-module ghcr.io/stephdl/lam:latest 1
```

The output of the command returns the instance name, for example `lam1`.

## Pages of the module

**Status** shows the services, the image and the volumes, with a button to open LAM.

**Settings** holds the host name, Let's Encrypt, the HTTP to HTTPS redirect, the user domain and
the list of the users allowed to log in to LAM. It warns while the default LAM passwords are in
use.

## Settings

Fill in the Settings page, or run `configure-module`:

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

Read the settings with `api-cli run module/lam1/get-configuration`. It also lists the user
domains of the cluster, and says whether a default LAM password is still in use.

Every field is required.

- `host`: host name of LAM, with at least one dot. It must not be used by another route of
  Traefik.
- `lets_encrypt`: request a Let's Encrypt certificate (true/false). Needs a public name pointing
  to the node.
- `http2https`: redirect HTTP to HTTPS (true/false).
- `ldap_domain`: the user domain to manage, OpenLDAP or Samba Active Directory.
- `ldap_admin_users`: the users of that domain allowed to log in to LAM, separated by commas.
  The Settings page takes one user per line.

Saving the settings restarts LAM. It is down for a few seconds.

### Who can log in

LAM shows the listed users in a list on its login page. Each one logs in with the password of
their domain account. LAM then works on the directory with that account: a user can only change
what the directory lets them change. On Active Directory, give them write rights, for example
through the Domain Admins group.

The module finds the listed users here:

| User domain | Entry of a listed user |
| --- | --- |
| OpenLDAP | `uid=<user>,ou=People,<base>` |
| Active Directory | `CN=<user>,CN=Users,<base>` |

On Active Directory, `CN` is the full name of the account, not always its login name. A user
whose entry is elsewhere does not appear in the list.

### Change the user domain

Changing `ldap_domain` writes a new LAM configuration for the new domain. The settings you made
in the LAM web interface are lost. The two LAM passwords are kept.

## The two LAM passwords

LAM has two passwords of its own, apart from the domain accounts. Both start as `lam`.

| Password | Protects |
| --- | --- |
| General settings | the LAM main configuration, at **LAM configuration > Edit general settings** |
| Server profile | the profile `lam` that connects to the domain, at **LAM configuration > Edit server profiles** |

Change both right after the install, from the login page of LAM. Anyone who reaches the page and
knows `lam` can change how LAM connects to your domain. The Settings page of the module warns
while one of them is still `lam`.

The module keeps both passwords across restarts, updates, a change of user domain and a restore.

## Backup and restore

The backup holds the LAM configuration: the general settings, the server profile and the two
LAM password hashes. It holds no account: the accounts live in the user domain, which has its own
backup.

A restore gives back the settings and the LAM configuration. It turns off Let's Encrypt and the
HTTP to HTTPS redirect, since the host name may not point to the new node yet. Turn them on again
in Settings once it does.

If the user domain is not in the cluster at restore time, LAM starts but cannot reach any
directory. Once the domain is back, save the settings again.

A restore, a clone and a move turn Let's Encrypt off, because the DNS may still point to the
old node. Turn it on again in Settings when the host name points to the new one.

## Update

An update restarts LAM on the new image. The LAM configuration and the two passwords stay.

## Uninstall

```sh
remove-module --no-preserve lam1
```

The Traefik route goes with it. The user domain and its accounts stay.

## Troubleshooting

Read the logs of the module in the NS8 interface, or on the node, as root:

```sh
journalctl _UID=$(id -u lam1) -f
```

Show the module environment:

```sh
runagent -m lam1 env
```

A user does not appear in the login list of LAM: check the spelling in `ldap_admin_users`, then
check that the entry is in `ou=People` or `CN=Users`, as in the table above.

A user logs in but cannot save a change: the domain account lacks write rights.

LAM shows a connection error after the user domain moved or changed its password: save the
settings again. LAM then reads the domain settings again.
