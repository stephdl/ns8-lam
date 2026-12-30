# Administratorhandbuch

[English](../admin-guide.md) · [Français](../fr/admin-guide.md) · [Español](../es/admin-guide.md) · [Italiano](../it/admin-guide.md) · **Deutsch**

Dieses Handbuch ist für den NS8-Administrator, der das Modul betreibt. Die Personen, die in
LAM Konten verwalten, haben ein eigenes [Benutzerhandbuch](user-guide.md). Wie das Modul intern
funktioniert, steht in der [Architektur](architecture.md).

Die Beispiele verwenden die Instanz `lam1`.

## Installation

Das Modul benötigt NethServer 8 Core 3.20.1 oder neuer. Legen Sie zuerst die Benutzerdomäne
an: Ohne eine solche hat LAM nichts zu verwalten.

```sh
add-module ghcr.io/stephdl/lam:latest 1
```

Die Ausgabe des Befehls liefert den Namen der Instanz, zum Beispiel `lam1`.

## Seiten des Moduls

**Status** zeigt die Dienste, das Image und die Volumes, mit einer Schaltfläche zum Öffnen von
LAM.

**Einstellungen** enthält den Hostnamen, Let's Encrypt, die Umleitung von HTTP auf HTTPS, die
Benutzerdomäne und die Liste der Benutzer, die sich bei LAM anmelden dürfen. Die Seite warnt,
solange die Standardpasswörter von LAM verwendet werden.

## Einstellungen

Füllen Sie die Seite Einstellungen aus, oder führen Sie `configure-module` aus:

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

Lesen Sie die Einstellungen mit `api-cli run module/lam1/get-configuration`. Die Ausgabe
listet auch die Benutzerdomänen des Clusters auf und sagt, ob noch ein Standardpasswort von
LAM verwendet wird.

Jedes Feld ist erforderlich.

- `host`: Hostname von LAM, mit mindestens einem Punkt. Er darf nicht von einer anderen Route
  von Traefik verwendet werden.
- `lets_encrypt`: ein Let's-Encrypt-Zertifikat anfordern (true/false). Benötigt einen
  öffentlichen Namen, der auf den Knoten zeigt.
- `http2https`: HTTP auf HTTPS umleiten (true/false).
- `ldap_domain`: die zu verwaltende Benutzerdomäne, OpenLDAP oder Samba Active Directory.
- `ldap_admin_users`: die Benutzer dieser Domäne, die sich bei LAM anmelden dürfen, durch
  Kommas getrennt. Die Seite Einstellungen erwartet einen Benutzer pro Zeile.

Das Speichern der Einstellungen startet LAM neu. LAM ist für einige Sekunden nicht erreichbar.

### Wer sich anmelden kann

LAM zeigt die aufgeführten Benutzer in einer Liste auf seiner Anmeldeseite. Jeder meldet sich
mit dem Passwort seines Domänenkontos an. LAM arbeitet dann mit diesem Konto auf dem
Verzeichnis: Ein Benutzer kann nur ändern, was das Verzeichnis ihn ändern lässt. Geben Sie den
Benutzern bei Active Directory Schreibrechte, zum Beispiel über die Gruppe Domain Admins.

Das Modul findet die aufgeführten Benutzer hier:

| Benutzerdomäne | Eintrag eines aufgeführten Benutzers |
| --- | --- |
| OpenLDAP | `uid=<user>,ou=People,<base>` |
| Active Directory | `CN=<user>,CN=Users,<base>` |

Bei Active Directory ist `CN` der vollständige Name des Kontos, nicht immer sein Anmeldename.
Ein Benutzer, dessen Eintrag anderswo liegt, erscheint nicht in der Liste.

### Die Benutzerdomäne wechseln

Eine Änderung von `ldap_domain` schreibt eine neue LAM-Konfiguration für die neue Domäne. Die
in der Weboberfläche von LAM vorgenommenen Einstellungen gehen verloren. Die beiden
LAM-Passwörter bleiben erhalten.

## Die beiden LAM-Passwörter

LAM hat zwei eigene Passwörter, unabhängig von den Domänenkonten. Beide lauten anfangs `lam`.

| Passwort | Schützt |
| --- | --- |
| Allgemeine Einstellungen | die Hauptkonfiguration von LAM, unter **LAM-Einstellungen > Allgemeine Einstellungen ändern** |
| Serverprofil | das Profil `lam`, das sich mit der Domäne verbindet, unter **LAM-Einstellungen > Serverprofile ändern** |

Ändern Sie beide direkt nach der Installation, von der Anmeldeseite von LAM aus. Wer die Seite
erreicht und `lam` kennt, kann ändern, wie LAM sich mit Ihrer Domäne verbindet. Die Seite
Einstellungen des Moduls warnt, solange eines von ihnen noch `lam` ist.

Das Modul bewahrt beide Passwörter über Neustarts, Updates, einen Wechsel der Benutzerdomäne
und eine Wiederherstellung hinweg.

## Backup und Wiederherstellung

Das Backup enthält die LAM-Konfiguration: die allgemeinen Einstellungen, das Serverprofil und
die beiden Passwort-Hashes von LAM. Es enthält kein Konto: Die Konten liegen in der
Benutzerdomäne, die ihr eigenes Backup hat.

Eine Wiederherstellung bringt die Einstellungen und die LAM-Konfiguration zurück. Sie schaltet
Let's Encrypt und die Umleitung von HTTP auf HTTPS aus, da der Hostname möglicherweise noch
nicht auf den neuen Knoten zeigt. Schalten Sie beide in den Einstellungen wieder ein, sobald
er das tut.

Ist die Benutzerdomäne zum Zeitpunkt der Wiederherstellung nicht im Cluster, startet LAM, kann
aber kein Verzeichnis erreichen. Sobald die Domäne wieder da ist, speichern Sie die
Einstellungen erneut.

Eine Wiederherstellung, ein Klon und eine Verschiebung deaktivieren Let's Encrypt, weil das DNS
möglicherweise noch auf den alten Knoten zeigt. Aktivieren Sie es in den Einstellungen wieder,
wenn der Hostname auf den neuen Knoten zeigt.

## Update

Ein Update startet LAM mit dem neuen Image neu. Die LAM-Konfiguration und die beiden
Passwörter bleiben erhalten.

## Deinstallieren

```sh
remove-module --no-preserve lam1
```

Die Traefik-Route wird mit entfernt. Die Benutzerdomäne und ihre Konten bleiben.

## Fehlerbehebung

Lesen Sie die Protokolle des Moduls in der NS8-Oberfläche oder auf dem Knoten, als root:

```sh
journalctl _UID=$(id -u lam1) -f
```

Zeigen Sie die Umgebung des Moduls an:

```sh
runagent -m lam1 env
```

Ein Benutzer erscheint nicht in der Anmeldeliste von LAM: Prüfen Sie die Schreibweise in
`ldap_admin_users` und dann, ob der Eintrag in `ou=People` oder `CN=Users` liegt, wie in der
Tabelle oben.

Ein Benutzer meldet sich an, kann aber eine Änderung nicht speichern: Dem Domänenkonto fehlen
Schreibrechte.

LAM zeigt einen Verbindungsfehler, nachdem die Benutzerdomäne verschoben wurde oder ihr
Passwort geändert hat: Speichern Sie die Einstellungen erneut. LAM liest dann die
Einstellungen der Domäne neu ein.
