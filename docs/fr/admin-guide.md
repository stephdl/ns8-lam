# Guide de l'administrateur

[English](../admin-guide.md) · **Français** · [Español](../es/admin-guide.md) · [Italiano](../it/admin-guide.md) · [Deutsch](../de/admin-guide.md)

Ce guide s'adresse à l'administrateur NS8 qui gère le module. Les personnes qui gèrent les
comptes dans LAM ont leur propre [guide de l'utilisateur](user-guide.md). Le fonctionnement
interne du module est décrit dans [architecture](architecture.md).

Les exemples utilisent l'instance `lam1`.

## Installer

Le module nécessite NethServer 8 core 3.20.1 ou supérieur. Créez d'abord le domaine
utilisateur : sans lui, LAM n'a rien à gérer.

```sh
add-module ghcr.io/stephdl/lam:latest 1
```

La commande renvoie le nom de l'instance, par exemple `lam1`.

## Pages du module

**Statut** affiche les services, l'image et les volumes, avec un bouton pour ouvrir LAM.

**Paramètres** contient le nom d'hôte, Let's Encrypt, la redirection de HTTP vers HTTPS, le
domaine utilisateur et la liste des utilisateurs autorisés à se connecter à LAM. La page affiche
un avertissement tant que les mots de passe LAM par défaut sont utilisés.

## Paramètres

Remplissez la page Paramètres, ou exécutez `configure-module` :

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

Lisez les paramètres avec `api-cli run module/lam1/get-configuration`. La commande liste aussi
les domaines utilisateur du cluster, et indique si un mot de passe LAM par défaut est encore
utilisé.

Tous les champs sont obligatoires.

- `host` : nom d'hôte de LAM, avec au moins un point. Il ne doit pas être utilisé par une autre
  route de Traefik.
- `lets_encrypt` : demander un certificat Let's Encrypt (true/false). Nécessite un nom public
  qui pointe vers le nœud.
- `http2https` : rediriger HTTP vers HTTPS (true/false).
- `ldap_domain` : le domaine utilisateur à gérer, OpenLDAP ou Samba Active Directory.
- `ldap_admin_users` : les utilisateurs de ce domaine autorisés à se connecter à LAM, séparés
  par des virgules. La page Paramètres attend un utilisateur par ligne.

L'enregistrement des paramètres redémarre LAM. Il est indisponible pendant quelques secondes.

### Qui peut se connecter

LAM présente les utilisateurs listés dans une liste sur sa page de connexion. Chacun se connecte
avec le mot de passe de son compte du domaine. LAM travaille alors sur l'annuaire avec ce
compte : un utilisateur ne peut modifier que ce que l'annuaire lui permet de modifier. Sur
Active Directory, donnez-leur des droits d'écriture, par exemple par le groupe Domain Admins.

Le module cherche les utilisateurs listés ici :

| Domaine utilisateur | Entrée d'un utilisateur listé |
| --- | --- |
| OpenLDAP | `uid=<user>,ou=People,<base>` |
| Active Directory | `CN=<user>,CN=Users,<base>` |

Sur Active Directory, `CN` est le nom complet du compte, pas toujours son identifiant de
connexion. Un utilisateur dont l'entrée se trouve ailleurs n'apparaît pas dans la liste.

### Changer de domaine utilisateur

Changer `ldap_domain` écrit une nouvelle configuration de LAM pour le nouveau domaine. Les
réglages que vous avez faits dans l'interface web de LAM sont perdus. Les deux mots de passe de
LAM sont conservés.

## Les deux mots de passe de LAM

LAM a deux mots de passe qui lui sont propres, distincts des comptes du domaine. Les deux valent
`lam` au départ.

| Mot de passe | Protège |
| --- | --- |
| Paramètres généraux | la configuration principale de LAM, sous **Configuration de LAM > Modifier les paramètres généraux** |
| Profil de serveur | le profil `lam` qui se connecte au domaine, sous **Configuration de LAM > Modifier les profils** |

Changez les deux juste après l'installation, depuis la page de connexion de LAM. Toute personne
qui atteint la page et connaît `lam` peut modifier la façon dont LAM se connecte à votre
domaine. La page Paramètres du module affiche un avertissement tant que l'un d'eux vaut encore
`lam`.

Le module conserve les deux mots de passe lors des redémarrages, des mises à jour, d'un
changement de domaine utilisateur et d'une restauration.

## Sauvegarde et restauration

La sauvegarde contient la configuration de LAM : les paramètres généraux, le profil de serveur
et les deux empreintes de mot de passe de LAM. Elle ne contient aucun compte : les comptes se
trouvent dans le domaine utilisateur, qui a sa propre sauvegarde.

Une restauration rend les paramètres et la configuration de LAM. Elle désactive Let's Encrypt et
la redirection de HTTP vers HTTPS, puisque le nom d'hôte ne pointe peut-être pas encore vers le
nouveau nœud. Réactivez-les dans les Paramètres une fois que c'est le cas.

Si le domaine utilisateur n'est pas dans le cluster au moment de la restauration, LAM démarre
mais ne peut joindre aucun annuaire. Une fois le domaine de retour, enregistrez à nouveau les
paramètres.

Une restauration, un clonage et un déplacement désactivent Let's Encrypt, parce que le DNS peut
encore pointer vers l'ancien nœud. Réactivez-le dans les Paramètres quand le nom d'hôte pointe
vers le nouveau.

## Mise à jour

Une mise à jour redémarre LAM avec la nouvelle image. La configuration de LAM et les deux mots
de passe restent en place.

## Désinstaller

```sh
remove-module --no-preserve lam1
```

La route Traefik est supprimée avec le module. Le domaine utilisateur et ses comptes restent.

## Dépannage

Lisez les journaux du module dans l'interface NS8, ou sur le nœud, en root :

```sh
journalctl _UID=$(id -u lam1) -f
```

Affichez l'environnement du module :

```sh
runagent -m lam1 env
```

Un utilisateur n'apparaît pas dans la liste de connexion de LAM : vérifiez l'orthographe dans
`ldap_admin_users`, puis vérifiez que l'entrée se trouve dans `ou=People` ou `CN=Users`, comme
dans le tableau ci-dessus.

Un utilisateur se connecte mais ne peut pas enregistrer une modification : le compte du domaine
n'a pas les droits d'écriture.

LAM affiche une erreur de connexion après le déplacement du domaine utilisateur ou le
changement de son mot de passe : enregistrez à nouveau les paramètres. LAM relit alors les
paramètres du domaine.
