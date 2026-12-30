# Architecture

[English](../architecture.md) · **Français** · [Español](../es/architecture.md) · [Italiano](../it/architecture.md) · [Deutsch](../de/architecture.md)

Le fonctionnement interne de ns8-lam. Pour l'usage quotidien du module, voir le
[guide de l'administrateur](admin-guide.md).

## Réseau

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

Le core donne un seul port TCP. Le conteneur publie LAM avec ce port sur `127.0.0.1` du nœud,
derrière Traefik. Rien d'autre n'est ouvert.

Le conteneur utilise slirp4netns avec `allow_host_loopback` : la boucle locale du nœud
correspond à `10.0.2.2` à l'intérieur. Le nom `accountprovider` pointe vers cette adresse. LAM
atteint ainsi le proxy LDAP du nœud. Le port vient des paramètres du domaine utilisateur.

## Composants

Un seul conteneur, `lam`, à partir de l'image officielle `ghcr.io/ldapaccountmanager/lam`, dont
la version est fixée dans `build-images.sh`. Le module le démarre avec
`LAM_SKIP_PRECONFIGURE=true` : le module écrit lui-même la configuration de LAM.

| Volume ou fichier | Contenu |
| --- | --- |
| volume `config` | `/var/lib/ldap-account-manager/config`, le profil de serveur `lam.conf` |
| volume `etc` | `/etc/ldap-account-manager`, les paramètres généraux `config.cfg` |
| `state/lam-config/` | la copie des deux fichiers, que le module conserve et restaure |
| `state/discovery_ldap.env` | hôte, port, base, schéma et paramètres de liaison (bind) du domaine utilisateur |
| `templates/` | le premier `config.cfg`, et `lam.conf` pour OpenLDAP ou pour AD |

## Comment la configuration de LAM est écrite et conservée

LAM réécrit ses propres fichiers quand quelqu'un enregistre dans son interface web. Le module en
garde une copie dans `state/lam-config/` et la réécrit à chaque démarrage.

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

À chaque démarrage, `discover-ldap` écrit `discovery_ldap.env` à partir du domaine utilisateur.
Si le domaine est absent, comme pendant une restauration, il écrit une valeur de remplacement
qui ne pointe nulle part.

`write-ldap-conf` écrit ou met à jour ensuite les fichiers. Il construit les DN des admins à
partir de `ldap_admin_users` :

| Schéma | DN admin | Filtre de connexion | Types de compte |
| --- | --- | --- | --- |
| `rfc2307`, OpenLDAP | `uid=<user>,ou=People,<base>` | `uid=%USER%` | utilisateurs, groupes |
| `ad`, Samba AD | `CN=<user>,CN=Users,<base>` | `sAMAccountName=%USER%` | utilisateurs, groupes, machines |

Le profil de serveur utilise la méthode de connexion `list` : la page de connexion liste les DN
des admins. Les deux modèles utilisent le DN de base du domaine comme suffixe pour chaque type
de compte.

À l'arrêt, le module copie les fichiers hors du conteneur, puis `preserve-passwords` enregistre
dans l'environnement du module les empreintes du mot de passe des paramètres généraux et du mot
de passe du profil de serveur. Un nouveau `lam.conf` les réutilise. Un changement de domaine
utilisateur conserve donc les mots de passe. Sans empreinte enregistrée, les modèles utilisent
l'empreinte de `lam`. `get-configuration` renvoie `is_default_password` quand l'un des fichiers
contient encore cette empreinte.

Un changement de `ldap_domain` arrête LAM et supprime les deux fichiers. Le démarrage suivant
les écrit donc à nouveau à partir des modèles.

## Événements

`user-domain-changed` redémarre LAM quand l'événement désigne son domaine utilisateur et vient
de son nœud. Le redémarrage relit les paramètres du domaine.

## Sauvegarde et restauration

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

La sauvegarde contient les volumes `config` et `etc` ainsi que `state/lam-config`. Aucun compte
n'y figure : les comptes se trouvent dans le domaine utilisateur.

`restore-module` recopie les paramètres, définit la route Traefik, puis démarre LAM. La route
est définie avec Let's Encrypt désactivé, volontairement : le nom d'hôte ne pointe peut-être
pas encore vers le nouveau nœud. Elle redirige toujours HTTP vers HTTPS.

## Mise à jour

`update-module.d` exécute `40migrate_config_file`, qui supprime une configuration encore au
format YAML des anciennes versions de LAM, puis `80restart_services`, qui redémarre LAM.

## Actions

| Action | Effet |
| --- | --- |
| `create-module` | définit une licence LAM vide |
| `configure-module` | valide l'hôte, lie le domaine utilisateur, écrit les paramètres, définit la route, redémarre LAM |
| `get-configuration` | lit les paramètres, liste les domaines utilisateur, vérifie les mots de passe par défaut |
| `restore-module` | copie les paramètres, définit la route, démarre LAM |
| `destroy-module` | supprime la route Traefik |
