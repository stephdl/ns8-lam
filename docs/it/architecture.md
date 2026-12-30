# Architettura

[English](../architecture.md) · [Français](../fr/architecture.md) · [Español](../es/architecture.md) · **Italiano** · [Deutsch](../de/architecture.md)

Come funziona ns8-lam al suo interno. Per l'uso quotidiano del modulo, vedere la
[guida per l'amministratore](admin-guide.md).

## Rete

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

Il core assegna una porta TCP. Con questa, il container pubblica LAM su `127.0.0.1` del nodo,
dietro Traefik. Non è aperto nient'altro.

Il container usa slirp4netns con `allow_host_loopback`: al suo interno, il loopback del nodo è
`10.0.2.2`. Il nome `accountprovider` punta a questo indirizzo, quindi LAM raggiunge il proxy
LDAP del nodo. La porta proviene dalle impostazioni del dominio utenti.

## Componenti

Un solo container, `lam`, dall'immagine ufficiale `ghcr.io/ldapaccountmanager/lam`, con la
versione fissata in `build-images.sh`. Il modulo lo avvia con `LAM_SKIP_PRECONFIGURE=true`: è
il modulo stesso a scrivere la configurazione di LAM.

| Volume o file | Contiene |
| --- | --- |
| volume `config` | `/var/lib/ldap-account-manager/config`, il profilo del server `lam.conf` |
| volume `etc` | `/etc/ldap-account-manager`, le impostazioni generali `config.cfg` |
| `state/lam-config/` | la copia di entrambi i file che il modulo conserva e ripristina |
| `state/discovery_ldap.env` | host, porta, base, schema e impostazioni di bind del dominio utenti |
| `templates/` | il primo `config.cfg`, e `lam.conf` per OpenLDAP o per AD |

## Come viene scritta e conservata la configurazione di LAM

LAM riscrive i propri file quando qualcuno salva nella sua interfaccia web. Il modulo ne
conserva una copia in `state/lam-config/` e la riscrive a ogni avvio.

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

A ogni avvio, `discover-ldap` scrive `discovery_ldap.env` a partire dal dominio utenti. Se il
dominio manca, come durante un ripristino, scrive un valore segnaposto che non punta a nulla.

Poi `write-ldap-conf` scrive o aggiorna i file. Costruisce i DN degli amministratori a partire
da `ldap_admin_users`:

| Schema | DN amministratore | Filtro di accesso | Tipi di account |
| --- | --- | --- | --- |
| `rfc2307`, OpenLDAP | `uid=<user>,ou=People,<base>` | `uid=%USER%` | utenti, gruppi |
| `ad`, Samba AD | `CN=<user>,CN=Users,<base>` | `sAMAccountName=%USER%` | utenti, gruppi, computer |

Il profilo del server usa il metodo di accesso `list`: la pagina di accesso elenca i DN degli
amministratori. Entrambi i template usano il DN di base del dominio come suffisso per ogni tipo
di account.

All'arresto, il modulo copia i file fuori dal container, poi `preserve-passwords` memorizza
nell'ambiente del modulo gli hash della password delle impostazioni generali e della password
del profilo del server. Un nuovo `lam.conf` li riutilizza, quindi un cambio di dominio utenti
mantiene le password. In assenza di un hash salvato, i template usano l'hash di `lam`.
`get-configuration` restituisce `is_default_password` quando uno dei file contiene ancora
quell'hash.

Una modifica di `ldap_domain` ferma LAM e rimuove entrambi i file, così l'avvio successivo li
scrive di nuovo a partire dai template.

## Eventi

`user-domain-changed` riavvia LAM quando l'evento indica il suo dominio utenti e proviene dal
suo nodo. Il riavvio rilegge le impostazioni del dominio.

## Backup e ripristino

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

Il backup contiene i volumi `config` ed `etc` e `state/lam-config`. Non contiene alcun
account: gli account si trovano nel dominio utenti.

`restore-module` ricopia le impostazioni, configura la rotta di Traefik, poi avvia LAM. La rotta
viene configurata volutamente con Let's Encrypt e il reindirizzamento da HTTP a HTTPS
disattivati: il nome host potrebbe non puntare ancora al nuovo nodo.

## Aggiornamento

`update-module.d` esegue `40migrate_config_file`, che rimuove una configurazione ancora nel
formato YAML delle versioni precedenti di LAM, poi `80restart_services`, che riavvia LAM.

## Azioni

| Azione | Cosa fa |
| --- | --- |
| `create-module` | imposta una licenza LAM vuota |
| `configure-module` | valida l'host, collega il dominio utenti, scrive le impostazioni, configura la rotta, riavvia LAM |
| `get-configuration` | legge le impostazioni, elenca i domini utenti, controlla le password predefinite |
| `restore-module` | copia le impostazioni, configura la rotta, avvia LAM |
| `destroy-module` | rimuove la rotta di Traefik |
