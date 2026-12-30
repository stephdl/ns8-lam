# Guida utente

[English](../user-guide.md) · [Français](../fr/user-guide.md) · [Español](../es/user-guide.md) · **Italiano** · [Deutsch](../de/user-guide.md)

Questa guida è per chi gestisce in LAM gli account dell'azienda: creare utenti e gruppi,
reimpostare una password, disattivare un account. L'amministratore fornisce l'indirizzo, per
esempio `https://lam.example.org/`, e aggiunge l'account all'elenco degli utenti di LAM.

Gli altri utenti del dominio non possono accedere a LAM. Non possono cambiare qui la propria
password.

I nomi dei menu riportati di seguito sono quelli dell'interfaccia web di LAM. Per maggiori
informazioni, vedere il
[manuale di LAM](https://www.ldap-account-manager.org/lamcms/documentation).

## Accedere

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

Aprire l'indirizzo. Scegliere il proprio nome nella lista, poi digitare la password del proprio
account di dominio.

LAM lavora sulla directory a nome dell'utente che ha effettuato l'accesso. Si può modificare
solo ciò che la directory consente di modificare al proprio account. Se un salvataggio fallisce
con un errore di permessi, rivolgersi all'amministratore.

## Utenti

Aprire la scheda **Utenti**. Elenca gli account del dominio.

Per creare un utente, fare clic su **Nuovo utente**. Compilare i campi, impostare una password,
poi fare clic su **Salva**.

Per modificare un utente, fare clic sul suo nome, cambiare i campi, poi **Salva**.

Per reimpostare una password, aprire l'utente, poi usare **Imposta la password**. Comunicare la
nuova password all'utente in modo sicuro.

Per eliminare un utente, selezionarlo nella lista, poi **Eliminare gli utenti selezionati**.
L'operazione non può essere annullata.

## Gruppi

Aprire la scheda **Gruppi**. I gruppi si creano, modificano o eliminano allo stesso modo. Per
aggiungere un utente a un gruppo, aprire il gruppo, poi aggiungere l'utente ai suoi membri. Si
può fare anche dall'utente.

## Computer

Su un dominio Active Directory, la scheda **Computer** elenca i computer uniti al dominio.

## Prima di modificare molti account

LAM scrive direttamente nel dominio utenti. Tutte le applicazioni dell'azienda che usano il
dominio vedono subito la modifica: posta, file, chat. Una modifica errata può impedire alle
persone di accedere. Chiedere all'amministratore un backup del dominio prima di modifiche
estese.

## Uscire

Fare clic su **Scollegarsi** in alto a destra. Su un computer condiviso, chiudere il browser.
