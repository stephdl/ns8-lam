# Architektur

[English](../architecture.md) · [Français](../fr/architecture.md) · [Español](../es/architecture.md) · [Italiano](../it/architecture.md) · **Deutsch**

Wie ns8-lam intern funktioniert. Für die tägliche Nutzung des Moduls siehe das
[Administratorhandbuch](admin-guide.md).

## Netzwerk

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

Der Core vergibt einen TCP-Port. Der Container veröffentlicht LAM damit auf `127.0.0.1` des
Knotens, hinter Traefik. Sonst ist nichts offen.

Der Container verwendet slirp4netns mit `allow_host_loopback`: Das Loopback des Knotens ist im
Container `10.0.2.2`. Der Name `accountprovider` zeigt darauf, sodass LAM den LDAP-Proxy des
Knotens erreicht. Der Port stammt aus den Einstellungen der Benutzerdomäne.

## Komponenten

Ein Container, `lam`, aus dem offiziellen Image `ghcr.io/ldapaccountmanager/lam`, in
`build-images.sh` festgelegt. Das Modul startet ihn mit `LAM_SKIP_PRECONFIGURE=true`: Das Modul
schreibt die LAM-Konfiguration selbst.

| Volume oder Datei | Enthält |
| --- | --- |
| Volume `config` | `/var/lib/ldap-account-manager/config`, das Serverprofil `lam.conf` |
| Volume `etc` | `/etc/ldap-account-manager`, die allgemeinen Einstellungen `config.cfg` |
| `state/lam-config/` | die Kopie beider Dateien, die das Modul bewahrt und wiederherstellt |
| `state/discovery_ldap.env` | Host, Port, Base, Schema und Bind-Einstellungen der Benutzerdomäne |
| `templates/` | die erste `config.cfg` sowie `lam.conf` für OpenLDAP oder für AD |

## Wie die LAM-Konfiguration geschrieben und bewahrt wird

LAM schreibt seine eigenen Dateien neu, wenn jemand in seiner Weboberfläche speichert. Das
Modul hält eine Kopie in `state/lam-config/` und schreibt sie bei jedem Start zurück.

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

Bei jedem Start schreibt `discover-ldap` die Datei `discovery_ldap.env` aus der
Benutzerdomäne. Fehlt die Domäne, wie während einer Wiederherstellung, schreibt es einen
Platzhalter, der ins Leere zeigt.

`write-ldap-conf` schreibt oder aktualisiert dann die Dateien. Es bildet die Admin-DNs aus
`ldap_admin_users`:

| Schema | Admin-DN | Anmeldefilter | Kontotypen |
| --- | --- | --- | --- |
| `rfc2307`, OpenLDAP | `uid=<user>,ou=People,<base>` | `uid=%USER%` | Benutzer, Gruppen |
| `ad`, Samba AD | `CN=<user>,CN=Users,<base>` | `sAMAccountName=%USER%` | Benutzer, Gruppen, Hosts |

Das Serverprofil verwendet die Anmeldemethode `list`: Die Anmeldeseite listet die Admin-DNs
auf. Beide Vorlagen verwenden die Base-DN der Domäne als Suffix für jeden Kontotyp.

Beim Stoppen kopiert das Modul die Dateien aus dem Container, dann speichert
`preserve-passwords` die Hashes des Passworts der allgemeinen Einstellungen und des Passworts
des Serverprofils in der Umgebung des Moduls. Eine neue `lam.conf` verwendet sie wieder,
sodass ein Wechsel der Benutzerdomäne die Passwörter behält. Ohne gespeicherten Hash verwenden
die Vorlagen den Hash von `lam`. `get-configuration` meldet `is_default_password`, wenn eine
der Dateien noch diesen Hash enthält.

Eine Änderung von `ldap_domain` stoppt LAM und entfernt beide Dateien, sodass der nächste
Start sie erneut aus den Vorlagen schreibt.

## Ereignisse

`user-domain-changed` startet LAM neu, wenn das Ereignis seine Benutzerdomäne nennt und von
seinem Knoten kommt. Der Neustart liest die Einstellungen der Domäne neu ein.

## Backup und Wiederherstellung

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

Das Backup enthält die Volumes `config` und `etc` und `state/lam-config`. Kein Konto ist darin:
Die Konten liegen in der Benutzerdomäne.

`restore-module` kopiert die Einstellungen zurück, setzt die Traefik-Route und startet dann
LAM. Die Route wird absichtlich mit ausgeschaltetem Let's Encrypt und ausgeschalteter
Umleitung von HTTP auf HTTPS gesetzt: Der Hostname zeigt möglicherweise noch nicht auf den
neuen Knoten.

## Update

`update-module.d` führt `40migrate_config_file` aus, das eine Konfiguration entfernt, die noch
im YAML-Format älterer LAM-Versionen vorliegt, dann `80restart_services`, das LAM neu startet.

## Aktionen

| Aktion | Was sie tut |
| --- | --- |
| `create-module` | setzt eine leere LAM-Lizenz |
| `configure-module` | validiert den Host, bindet die Benutzerdomäne, schreibt die Einstellungen, setzt die Route, startet LAM neu |
| `get-configuration` | liest die Einstellungen, listet die Benutzerdomänen auf, prüft die Standardpasswörter |
| `restore-module` | kopiert die Einstellungen, setzt die Route, startet LAM |
| `destroy-module` | entfernt die Traefik-Route |
