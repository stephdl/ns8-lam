# ns8-lam

[English](README.md) · **Français** · [Español](README.es.md) · [Italiano](README.it.md) · [Deutsch](README.de.md)

[LDAP Account Manager](https://www.ldap-account-manager.org/) (LAM) pour
[NethServer 8](https://github.com/NethServer/ns8-core). Gérez les utilisateurs, les groupes et,
sur Active Directory, les ordinateurs d'un domaine utilisateur NS8 depuis une page web.

```mermaid
flowchart LR
    B[Browser] -- "https://host/" --> T["Traefik :443"]
    subgraph NS8["NS8 node"]
        T --> L["lam container<br/>web interface"]
        L -- "LDAP, as the<br/>logged in admin" --> P["LDAP proxy<br/>of the node"]
        P --> D[("NS8 user domain<br/>OpenLDAP or Samba AD")]
    end
```

Le module exécute l'image officielle de LAM. Traefik la publie sur son propre nom d'hôte. LAM
se connecte à un seul domaine utilisateur du cluster, à travers le proxy LDAP du nœud.

Les personnes qui gèrent les comptes se connectent avec leur propre compte du domaine. Seuls
les utilisateurs que vous listez dans les paramètres peuvent se connecter, et ils ne peuvent
faire que ce que l'annuaire autorise à leur compte.

> [!CAUTION]
> LAM écrit directement dans le domaine utilisateur. Une erreur à cet endroit affecte toutes les
> applications qui utilisent le domaine. Gardez une sauvegarde du domaine avant des
> modifications importantes.

## Documentation

- [Guide de l'administrateur](docs/fr/admin-guide.md) : pour l'administrateur NS8. Installation,
  paramètres, les deux mots de passe de LAM, sauvegarde, dépannage.
- [Guide de l'utilisateur](docs/fr/user-guide.md) : pour les personnes qui gèrent les comptes. Se
  connecter, créer des utilisateurs et des groupes, réinitialiser un mot de passe.
- [Architecture](docs/fr/architecture.md) : conteneur, comment la configuration de LAM est écrite
  et conservée, LDAP, sauvegarde et actions.

## Démarrage rapide

Le module nécessite NethServer 8 core 3.20.1 ou supérieur, et un domaine utilisateur dans le
cluster.

```sh
add-module ghcr.io/stephdl/lam:latest 1
```

La commande renvoie le nom de l'instance, par exemple `lam1`. Remplissez ensuite la page
Paramètres, ou exécutez :

```sh
api-cli run module/lam1/configure-module --data '{"host": "lam.example.org", "lets_encrypt": false, "http2https": true, "ldap_domain": "example.org", "ldap_admin_users": "administrator"}'
```

Let's Encrypt exige pour `host` un nom de domaine public valide, qui pointe vers le nœud.

Ouvrez `https://lam.example.org/`, puis changez les deux mots de passe LAM par défaut, qui
valent tous les deux `lam`. La page Paramètres affiche un avertissement tant qu'ils sont encore
utilisés. Consultez le guide de l'administrateur.

## Limites connues

- Un seul domaine utilisateur par instance.
- LAM ne trouve les utilisateurs admins listés que dans `ou=People` sur OpenLDAP et dans
  `CN=Users` sur Active Directory.
- Changer de domaine utilisateur réinitialise les paramètres de LAM, à l'exception de ses deux
  mots de passe.
- L'édition gratuite de LAM n'a pas de libre-service : les utilisateurs du domaine ne peuvent
  pas y changer leur propre mot de passe.

## Tests

Les tests Robot Framework de [tests/](tests/) installent un domaine utilisateur OpenLDAP avec un
utilisateur, installent le module, le configurent avec cet utilisateur comme admin de LAM,
relisent les paramètres, et vérifient que Traefik sert la page de connexion de LAM. Ils
suppriment ensuite le module et le domaine.

La CI les exécute dans une machine virtuelle QEMU après chaque construction d'image, avec le
workflow partagé de [ns8-github-actions](https://github.com/NethServer/ns8-github-actions). Pour
les lancer à la main, installez une fois le lanceur :

```sh
curl -o /tmp/run-ns8-tests https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh
install -m 0755 -Z /tmp/run-ns8-tests ~/.local/bin
```

Puis, depuis ce répertoire :

```sh
run-ns8-tests <leader address> ghcr.io/stephdl/lam:latest
```

Ajoutez `RUN_UI_TESTS=true` pour prendre aussi des captures d'écran des pages du module.

## Traductions

L'interface est traduite en anglais, français, italien, allemand, espagnol, portugais,
portugais du Brésil, basque et arabe, dans `ui/public/i18n/<lang>/translation.json`. Ce README
et les pages de `docs/` sont traduits en français, espagnol, italien et allemand, dans
`README.<lang>.md` et `docs/<lang>/`.
