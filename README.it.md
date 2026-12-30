# ns8-lam

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · **Italiano** · [Deutsch](README.de.md)

[LDAP Account Manager](https://www.ldap-account-manager.org/) (LAM) per
[NethServer 8](https://github.com/NethServer/ns8-core). Gestire da una pagina web gli utenti, i
gruppi e, su Active Directory, i computer di un dominio utenti NS8.

```mermaid
flowchart LR
    B[Browser] -- "https://host/" --> T["Traefik :443"]
    subgraph NS8["NS8 node"]
        T --> L["lam container<br/>web interface"]
        L -- "LDAP, as the<br/>logged in admin" --> P["LDAP proxy<br/>of the node"]
        P --> D[("NS8 user domain<br/>OpenLDAP or Samba AD")]
    end
```

Il modulo esegue l'immagine ufficiale di LAM. Traefik la pubblica sul proprio nome host. LAM si
collega a un solo dominio utenti del cluster, tramite il proxy LDAP del nodo.

Chi gestisce gli account accede con il proprio account di dominio. Possono accedere solo gli
utenti elencati nelle impostazioni, e possono fare solo ciò che la directory consente al loro
account.

> [!CAUTION]
> LAM scrive direttamente nel dominio utenti. Un errore qui si ripercuote su tutte le
> applicazioni che usano il dominio. Conservare un backup del dominio prima di modifiche estese.

## Documentazione

- [Guida per l'amministratore](docs/it/admin-guide.md): per l'amministratore NS8. Installazione,
  impostazioni, le due password di LAM, backup, risoluzione dei problemi.
- [Guida utente](docs/it/user-guide.md): per chi gestisce gli account. Accedere, creare utenti e
  gruppi, reimpostare una password.
- [Architettura](docs/it/architecture.md): container, come viene scritta e conservata la
  configurazione di LAM, LDAP, backup e azioni.

## Avvio rapido

Il modulo richiede NethServer 8 core 3.20.1 o successivo, e un dominio utenti nel cluster.

```sh
add-module ghcr.io/stephdl/lam:latest 1
```

L'output del comando restituisce il nome dell'istanza, per esempio `lam1`. Compilare poi la
pagina Impostazioni, oppure:

```sh
api-cli run module/lam1/configure-module --data '{"host": "lam.example.org", "lets_encrypt": false, "http2https": true, "ldap_domain": "example.org", "ldap_admin_users": "administrator"}'
```

Let's Encrypt richiede per `host` un nome di dominio pubblico valido, che punti al nodo.

Aprire `https://lam.example.org/`, poi cambiare le due password predefinite di LAM, entrambe
`lam`. La pagina Impostazioni mostra un avviso finché sono ancora in uso. Vedere la guida per
l'amministratore.

## Limiti noti

- Un solo dominio utenti per istanza.
- LAM trova gli utenti amministratori elencati solo in `ou=People` su OpenLDAP e in `CN=Users`
  su Active Directory.
- Il cambio del dominio utenti reimposta le impostazioni di LAM, tranne le sue due password.
- L'edizione gratuita di LAM non offre il self service: gli utenti del dominio non possono
  cambiare qui la propria password.

## Test

I test Robot Framework in [tests/](tests/) installano un dominio utenti OpenLDAP con un utente,
installano il modulo, lo configurano con quell'utente come amministratore di LAM, rileggono le
impostazioni e verificano che Traefik serva la pagina di accesso di LAM. Poi rimuovono il
modulo e il dominio.

La CI li esegue in una macchina virtuale QEMU dopo ogni build dell'immagine, con il workflow
condiviso di [ns8-github-actions](https://github.com/NethServer/ns8-github-actions). Per
eseguirli a mano, installare il runner una sola volta:

```sh
curl -o /tmp/run-ns8-tests https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh
install -m 0755 -Z /tmp/run-ns8-tests ~/.local/bin
```

Poi, da questa directory:

```sh
run-ns8-tests <leader address> ghcr.io/stephdl/lam:latest
```

Aggiungere `RUN_UI_TESTS=true` per acquisire anche gli screenshot delle pagine del modulo.

## Traduzioni

L'interfaccia è tradotta in inglese, francese, italiano, tedesco, spagnolo, portoghese,
portoghese brasiliano, basco e arabo, in `ui/public/i18n/<lang>/translation.json`. Questo
README e le pagine di `docs/` sono tradotti in francese, spagnolo, italiano e tedesco, in
`README.<lang>.md` e `docs/<lang>/`.
