# Benutzerhandbuch

[English](../user-guide.md) · [Français](../fr/user-guide.md) · [Español](../es/user-guide.md) · [Italiano](../it/user-guide.md) · **Deutsch**

Dieses Handbuch ist für die Personen, die in LAM die Konten des Unternehmens verwalten:
Benutzer und Gruppen anlegen, ein Passwort zurücksetzen, ein Konto deaktivieren. Ihr
Administrator gibt Ihnen die Adresse, etwa `https://lam.example.org/`, und fügt Ihr Konto zur
Liste der LAM-Benutzer hinzu.

Die anderen Benutzer der Domäne können sich nicht bei LAM anmelden. Sie können ihr eigenes
Passwort hier nicht ändern.

Die folgenden Menünamen stammen aus der Weboberfläche von LAM. Mehr dazu im
[LAM-Handbuch](https://www.ldap-account-manager.org/lamcms/documentation).

## Anmelden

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

Öffnen Sie die Adresse. Wählen Sie Ihren Namen in der Liste und geben Sie dann das Passwort
Ihres Domänenkontos ein.

LAM arbeitet in Ihrem Namen auf dem Verzeichnis. Sie können nur ändern, was das Verzeichnis
Ihr Konto ändern lässt. Schlägt ein Speichern mit einem Berechtigungsfehler fehl, fragen Sie
Ihren Administrator.

## Benutzer

Öffnen Sie die Registerkarte **Benutzer**. Sie listet die Konten der Domäne auf.

Um einen Benutzer anzulegen, klicken Sie auf **Neuer Benutzer**. Füllen Sie die Felder aus,
setzen Sie ein Passwort und klicken Sie dann auf **Speichern**.

Um einen Benutzer zu ändern, klicken Sie auf seinen Namen, ändern Sie die Felder und klicken
Sie dann auf **Speichern**.

Um ein Passwort zurückzusetzen, öffnen Sie den Benutzer und verwenden Sie dann
**Passwort setzen**. Teilen Sie dem Benutzer das neue Passwort auf sicherem Weg mit.

Um einen Benutzer zu löschen, wählen Sie ihn in der Liste aus und dann
**Ausgewählte Benutzer löschen**. Dies kann nicht rückgängig gemacht werden.

## Gruppen

Öffnen Sie die Registerkarte **Gruppen**. Sie legen eine Gruppe auf dieselbe Weise an, ändern
oder löschen sie. Um einen Benutzer zu einer Gruppe hinzuzufügen, öffnen Sie die Gruppe und
fügen Sie den Benutzer zu ihren Mitgliedern hinzu. Sie können das auch vom Benutzer aus tun.

## Computer

In einer Active-Directory-Domäne listet die Registerkarte **Hosts** die in die Domäne
aufgenommenen Computer auf.

## Bevor Sie viele Konten ändern

LAM schreibt direkt in die Benutzerdomäne. Jede Anwendung des Unternehmens, die die Domäne
verwendet, sieht die Änderung sofort: E-Mail, Dateien, Chat. Eine falsche Änderung kann
Personen aussperren. Bitten Sie Ihren Administrator vor größeren Änderungen um ein Backup der
Domäne.

## Abmelden

Klicken Sie oben rechts auf **Abmelden**. Schließen Sie auf einem gemeinsam genutzten
Computer den Browser.
