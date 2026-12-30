# Guida per l'amministratore

[English](../admin-guide.md) · [Français](../fr/admin-guide.md) · [Español](../es/admin-guide.md) · **Italiano** · [Deutsch](../de/admin-guide.md)

Questa guida è per l'amministratore NS8 che gestisce il modulo. Chi gestisce gli account in LAM
ha la propria [guida utente](user-guide.md). Il funzionamento interno del modulo è descritto in
[architettura](architecture.md).

Gli esempi usano l'istanza `lam1`.

## Installazione

Il modulo richiede NethServer 8 core 3.20.1 o successivo. Creare prima il dominio utenti: senza
dominio, LAM non ha nulla da gestire.

```sh
add-module ghcr.io/stephdl/lam:latest 1
```

L'output del comando restituisce il nome dell'istanza, per esempio `lam1`.

## Pagine del modulo

**Stato** mostra i servizi, l'immagine e i volumi, con un pulsante per aprire LAM.

**Impostazioni** contiene il nome host, Let's Encrypt, il reindirizzamento da HTTP a HTTPS, il
dominio utenti e l'elenco degli utenti autorizzati ad accedere a LAM. Mostra un avviso finché
sono in uso le password predefinite di LAM.

## Impostazioni

Compilare la pagina Impostazioni, oppure eseguire `configure-module`:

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

Leggere le impostazioni con `api-cli run module/lam1/get-configuration`. Il comando elenca anche
i domini utenti del cluster, e indica se una password predefinita di LAM è ancora in uso.

Tutti i campi sono obbligatori.

- `host`: nome host di LAM, con almeno un punto. Non deve essere usato da un'altra rotta di
  Traefik.
- `lets_encrypt`: richiede un certificato Let's Encrypt (true/false). Serve un nome pubblico che
  punti al nodo.
- `http2https`: reindirizza HTTP verso HTTPS (true/false).
- `ldap_domain`: il dominio utenti da gestire, OpenLDAP o Samba Active Directory.
- `ldap_admin_users`: gli utenti di quel dominio autorizzati ad accedere a LAM, separati da
  virgole. La pagina Impostazioni richiede un utente per riga.

Il salvataggio delle impostazioni riavvia LAM. Resta fermo per alcuni secondi.

### Chi può accedere

LAM mostra gli utenti elencati in una lista nella sua pagina di accesso. Ognuno accede con la
password del proprio account di dominio. LAM lavora poi sulla directory con quell'account: un
utente può modificare solo ciò che la directory gli consente di modificare. Su Active
Directory, concedere loro i diritti di scrittura, per esempio tramite il gruppo Domain Admins.

Il modulo cerca gli utenti elencati qui:

| Dominio utenti | Voce di un utente elencato |
| --- | --- |
| OpenLDAP | `uid=<user>,ou=People,<base>` |
| Active Directory | `CN=<user>,CN=Users,<base>` |

Su Active Directory, `CN` è il nome completo dell'account, non sempre il suo nome di accesso. Un
utente la cui voce si trova altrove non compare nella lista.

### Cambiare il dominio utenti

La modifica di `ldap_domain` scrive una nuova configurazione di LAM per il nuovo dominio. Le
impostazioni fatte nell'interfaccia web di LAM vanno perse. Le due password di LAM vengono
mantenute.

## Le due password di LAM

LAM ha due password proprie, distinte dagli account di dominio. Entrambe sono inizialmente
`lam`.

| Password | Protegge |
| --- | --- |
| Impostazioni generali | la configurazione principale di LAM, in **Configurazione di LAM > Modifica le impostazioni generali** |
| Profilo del server | il profilo `lam` che si collega al dominio, in **Configurazione di LAM > Modifica i profili del server** |

Cambiarle entrambe subito dopo l'installazione, dalla pagina di accesso di LAM. Chiunque
raggiunga la pagina e conosca `lam` può modificare il modo in cui LAM si collega al dominio. La
pagina Impostazioni del modulo mostra un avviso finché una delle due è ancora `lam`.

Il modulo conserva entrambe le password dopo riavvii, aggiornamenti, un cambio di dominio utenti
e un ripristino.

## Backup e ripristino

Il backup contiene la configurazione di LAM: le impostazioni generali, il profilo del server e
gli hash delle due password di LAM. Non contiene alcun account: gli account si trovano nel
dominio utenti, che ha un proprio backup.

Un ripristino restituisce le impostazioni e la configurazione di LAM. Disattiva Let's Encrypt e
il reindirizzamento da HTTP a HTTPS, perché il nome host potrebbe non puntare ancora al nuovo
nodo. Riattivarli in Impostazioni quando il nome punta al nuovo nodo.

Se al momento del ripristino il dominio utenti non è presente nel cluster, LAM si avvia ma non
può raggiungere alcuna directory. Quando il dominio è di nuovo disponibile, salvare di nuovo le
impostazioni.

Un ripristino, una clonazione e uno spostamento disattivano Let's Encrypt, perché il DNS
potrebbe puntare ancora al vecchio nodo. Riattivarlo nelle Impostazioni quando il nome host
punta a quello nuovo.

## Aggiornamento

Un aggiornamento riavvia LAM con la nuova immagine. La configurazione di LAM e le due password
restano.

## Disinstallazione

```sh
remove-module --no-preserve lam1
```

La rotta di Traefik viene rimossa insieme al modulo. Il dominio utenti e i suoi account
restano.

## Risoluzione dei problemi

Leggere i log del modulo nell'interfaccia NS8, oppure sul nodo, come root:

```sh
journalctl _UID=$(id -u lam1) -f
```

Mostrare l'ambiente del modulo:

```sh
runagent -m lam1 env
```

Un utente non compare nella lista di accesso di LAM: controllare l'ortografia in
`ldap_admin_users`, poi controllare che la voce si trovi in `ou=People` o `CN=Users`, come
nella tabella precedente.

Un utente accede ma non riesce a salvare una modifica: all'account di dominio mancano i diritti
di scrittura.

LAM mostra un errore di connessione dopo che il dominio utenti è stato spostato o ha cambiato
password: salvare di nuovo le impostazioni. LAM rilegge così le impostazioni del dominio.
