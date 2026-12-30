# ns8-lam

**English** · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Deutsch](README.de.md)

[LDAP Account Manager](https://www.ldap-account-manager.org/) (LAM) for
[NethServer 8](https://github.com/NethServer/ns8-core). Manage the users, groups and, on Active
Directory, the computers of an NS8 user domain from a web page.

```mermaid
flowchart LR
    B[Browser] -- "https://host/" --> T["Traefik :443"]
    subgraph NS8["NS8 node"]
        T --> L["lam container<br/>web interface"]
        L -- "LDAP, as the<br/>logged in admin" --> P["LDAP proxy<br/>of the node"]
        P --> D[("NS8 user domain<br/>OpenLDAP or Samba AD")]
    end
```

The module runs the official LAM image. Traefik publishes it on its own host name. LAM connects
to one user domain of the cluster, through the LDAP proxy of the node.

The people who manage accounts log in with their own domain account. Only the users you list in
the settings can log in, and they can only do what the directory lets their account do.

> [!CAUTION]
> LAM writes directly to the user domain. A mistake there affects every application that uses
> the domain. Keep a backup of the domain before large changes.

## Documentation

- [Admin guide](docs/admin-guide.md): for the NS8 administrator. Install, settings, the two LAM
  passwords, backup, troubleshooting.
- [User guide](docs/user-guide.md): for the people who manage accounts. Log in, create users and
  groups, reset a password.
- [Architecture](docs/architecture.md): container, how the LAM configuration is written and kept,
  LDAP, backup and actions.

## Quick start

The module needs NethServer 8 core 3.20.1 or later, and a user domain in the cluster.

```sh
add-module ghcr.io/stephdl/lam:latest 1
```

The output of the command returns the instance name, for example `lam1`. Then fill in the
Settings page, or:

```sh
api-cli run module/lam1/configure-module --data '{"host": "lam.example.org", "lets_encrypt": false, "http2https": true, "ldap_domain": "example.org", "ldap_admin_users": "administrator"}'
```

Let's Encrypt needs a valid public domain name for `host`, pointing to the node.

Open `https://lam.example.org/`, then change the two default LAM passwords, both `lam`. The
Settings page warns while they are still in use. See the admin guide.

## Known limits

- One user domain per instance.
- LAM finds the listed admin users only in `ou=People` on OpenLDAP and in `CN=Users` on Active
  Directory.
- Changing the user domain resets the LAM settings, except its two passwords.
- The free LAM edition has no self service: the users of the domain cannot change their own
  password here.

## Testing

The Robot Framework tests in [tests/](tests/) install an OpenLDAP user domain with one user,
install the module, configure it with that user as LAM admin, read the settings back, and check
that Traefik serves the LAM login page. Then they remove the module and the domain.

The CI runs them in a QEMU virtual machine after each image build, with the shared workflow of
[ns8-github-actions](https://github.com/NethServer/ns8-github-actions). To run them by hand,
install the runner once:

```sh
curl -o /tmp/run-ns8-tests https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh
install -m 0755 -Z /tmp/run-ns8-tests ~/.local/bin
```

Then, from this directory:

```sh
run-ns8-tests <leader address> ghcr.io/stephdl/lam:latest
```

Add `RUN_UI_TESTS=true` to also take screenshots of the module pages.

## Translations

The UI is translated into English, French, Italian, German, Spanish, Portuguese, Brazilian
Portuguese, Basque and Arabic, in `ui/public/i18n/<lang>/translation.json`. This README and the
pages of `docs/` are translated into French, Spanish, Italian and German, in `README.<lang>.md`
and `docs/<lang>/`.
