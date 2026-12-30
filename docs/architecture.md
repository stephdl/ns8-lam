# Architecture

**English** · [Français](fr/architecture.md) · [Español](es/architecture.md) · [Italiano](it/architecture.md) · [Deutsch](de/architecture.md)

How ns8-lam works inside. For the daily use of the module, see the
[admin guide](admin-guide.md).

## Network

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

The core gives one TCP port. The container publishes LAM on `127.0.0.1` of the node with it,
behind Traefik. Nothing else is open.

The container uses slirp4netns with `allow_host_loopback`: the node loopback is `10.0.2.2`
inside. The name `accountprovider` points to it, so LAM reaches the LDAP proxy of the node. The
port comes from the user domain settings.

## Components

One container, `lam`, from the official image `ghcr.io/ldapaccountmanager/lam`, pinned in
`build-images.sh`. The module starts it with `LAM_SKIP_PRECONFIGURE=true`: the module writes the
LAM configuration itself.

| Volume or file | Holds |
| --- | --- |
| volume `config` | `/var/lib/ldap-account-manager/config`, the server profile `lam.conf` |
| volume `etc` | `/etc/ldap-account-manager`, the general settings `config.cfg` |
| `state/lam-config/` | the copy of both files the module keeps and restores |
| `state/discovery_ldap.env` | host, port, base, schema and bind settings of the user domain |
| `templates/` | the first `config.cfg`, and `lam.conf` for OpenLDAP or for AD |

## How the LAM configuration is written and kept

LAM rewrites its own files when someone saves in its web interface. The module keeps a copy in
`state/lam-config/` and writes it back at each start.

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

At each start, `discover-ldap` writes `discovery_ldap.env` from the user domain. If the domain is
missing, as during a restore, it writes a placeholder that points to nowhere.

`write-ldap-conf` then writes or updates the files. It builds the admin DNs from
`ldap_admin_users`:

| Schema | Admin DN | Login filter | Account types |
| --- | --- | --- | --- |
| `rfc2307`, OpenLDAP | `uid=<user>,ou=People,<base>` | `uid=%USER%` | users, groups |
| `ad`, Samba AD | `CN=<user>,CN=Users,<base>` | `sAMAccountName=%USER%` | users, groups, hosts |

The server profile uses the login method `list`: the login page lists the admin DNs. Both
templates use the base DN of the domain as suffix for every account type.

At stop, the module copies the files out of the container, then `preserve-passwords` stores the
hashes of the general settings password and of the server profile password in the module
environment. A new `lam.conf` reuses them, so a change of user domain keeps the passwords. With no
saved hash, the templates use the hash of `lam`. `get-configuration` reports
`is_default_password` when one of the files still holds that hash.

A change of `ldap_domain` stops LAM and removes both files, so the next start writes them again
from the templates.

## Events

`user-domain-changed` restarts LAM when the event names its user domain and comes from its node.
The restart reads the domain settings again.

## Backup and restore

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

The backup holds the volumes `config` and `etc` and `state/lam-config`. No account is in it: they
live in the user domain.

`restore-module` copies the settings back, sets the Traefik route, then starts LAM. The route
is set with Let's Encrypt off, on purpose: the host name may not point to the new node yet. It
always redirects HTTP to HTTPS.

## Update

`update-module.d` runs `40migrate_config_file`, which removes a configuration still in the YAML
format of older LAM releases, then `80restart_services`, which restarts LAM.

## Actions

| Action | Does |
| --- | --- |
| `create-module` | sets an empty LAM license |
| `configure-module` | validates the host, binds the user domain, writes the settings, sets the route, restarts LAM |
| `get-configuration` | reads the settings, lists the user domains, checks the default passwords |
| `restore-module` | copies the settings, sets the route, starts LAM |
| `destroy-module` | removes the Traefik route |
