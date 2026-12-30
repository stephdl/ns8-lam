# ns8-lam

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · **Deutsch**

[LDAP Account Manager](https://www.ldap-account-manager.org/) (LAM) für
[NethServer 8](https://github.com/NethServer/ns8-core). Verwalten Sie die Benutzer, die Gruppen
und, bei Active Directory, die Computer einer NS8-Benutzerdomäne über eine Webseite.

```mermaid
flowchart LR
    B[Browser] -- "https://host/" --> T["Traefik :443"]
    subgraph NS8["NS8 node"]
        T --> L["lam container<br/>web interface"]
        L -- "LDAP, as the<br/>logged in admin" --> P["LDAP proxy<br/>of the node"]
        P --> D[("NS8 user domain<br/>OpenLDAP or Samba AD")]
    end
```

Das Modul führt das offizielle LAM-Image aus. Traefik veröffentlicht es unter einem eigenen
Hostnamen. LAM verbindet sich über den LDAP-Proxy des Knotens mit einer Benutzerdomäne des
Clusters.

Die Personen, die Konten verwalten, melden sich mit ihrem eigenen Domänenkonto an. Nur die
Benutzer, die Sie in den Einstellungen aufführen, können sich anmelden, und sie können nur das
tun, was das Verzeichnis ihrem Konto erlaubt.

> [!CAUTION]
> LAM schreibt direkt in die Benutzerdomäne. Ein Fehler dort betrifft jede Anwendung, die die
> Domäne verwendet. Halten Sie vor größeren Änderungen ein Backup der Domäne bereit.

## Dokumentation

- [Administratorhandbuch](docs/de/admin-guide.md): für den NS8-Administrator. Installation,
  Einstellungen, die beiden LAM-Passwörter, Backup, Fehlerbehebung.
- [Benutzerhandbuch](docs/de/user-guide.md): für die Personen, die Konten verwalten. Anmelden,
  Benutzer und Gruppen anlegen, ein Passwort zurücksetzen.
- [Architektur](docs/de/architecture.md): Container, wie die LAM-Konfiguration geschrieben und
  bewahrt wird, LDAP, Backup und Aktionen.

## Schnellstart

Das Modul benötigt NethServer 8 Core 3.20.1 oder neuer und eine Benutzerdomäne im Cluster.

```sh
add-module ghcr.io/stephdl/lam:latest 1
```

Die Ausgabe des Befehls liefert den Namen der Instanz, zum Beispiel `lam1`. Füllen Sie dann
die Seite Einstellungen aus, oder:

```sh
api-cli run module/lam1/configure-module --data '{"host": "lam.example.org", "lets_encrypt": false, "http2https": true, "ldap_domain": "example.org", "ldap_admin_users": "administrator"}'
```

Let's Encrypt benötigt für `host` einen gültigen öffentlichen Domainnamen, der auf den Knoten
zeigt.

Öffnen Sie `https://lam.example.org/` und ändern Sie dann die beiden Standardpasswörter von
LAM, beide `lam`. Die Seite Einstellungen warnt, solange sie noch verwendet werden. Siehe das
Administratorhandbuch.

## Bekannte Einschränkungen

- Eine Benutzerdomäne je Instanz.
- LAM findet die aufgeführten Administratoren nur in `ou=People` bei OpenLDAP und in
  `CN=Users` bei Active Directory.
- Ein Wechsel der Benutzerdomäne setzt die LAM-Einstellungen zurück, außer den beiden
  Passwörtern.
- Die freie LAM-Edition hat keinen Self Service: Die Benutzer der Domäne können ihr eigenes
  Passwort hier nicht ändern.

## Tests

Die Robot-Framework-Tests in [tests/](tests/) installieren eine OpenLDAP-Benutzerdomäne mit
einem Benutzer, installieren das Modul, konfigurieren es mit diesem Benutzer als
LAM-Administrator, lesen die Einstellungen zurück und prüfen, dass Traefik die Anmeldeseite
von LAM ausliefert. Danach entfernen sie das Modul und die Domäne.

Die CI führt sie nach jedem Image-Bau in einer virtuellen QEMU-Maschine aus, mit dem
gemeinsamen Workflow von
[ns8-github-actions](https://github.com/NethServer/ns8-github-actions). Um sie von Hand
auszuführen, installieren Sie einmal den Runner:

```sh
curl -o /tmp/run-ns8-tests https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh
install -m 0755 -Z /tmp/run-ns8-tests ~/.local/bin
```

Dann aus diesem Verzeichnis:

```sh
run-ns8-tests <leader address> ghcr.io/stephdl/lam:latest
```

Fügen Sie `RUN_UI_TESTS=true` hinzu, um zusätzlich Bildschirmfotos der Modulseiten zu
erstellen.

## Übersetzungen

Die Oberfläche ist ins Englische, Französische, Italienische, Deutsche, Spanische,
Portugiesische, brasilianische Portugiesisch, Baskische und Arabische übersetzt, in
`ui/public/i18n/<lang>/translation.json`. Diese README und die Seiten in `docs/` sind ins
Französische, Spanische, Italienische und Deutsche übersetzt, in `README.<lang>.md` und
`docs/<lang>/`.
