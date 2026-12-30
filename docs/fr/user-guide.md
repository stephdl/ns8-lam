# Guide de l'utilisateur

[English](../user-guide.md) · **Français** · [Español](../es/user-guide.md) · [Italiano](../it/user-guide.md) · [Deutsch](../de/user-guide.md)

Ce guide s'adresse aux personnes qui gèrent les comptes de l'entreprise dans LAM : créer des
utilisateurs et des groupes, réinitialiser un mot de passe, désactiver un compte. Votre
administrateur vous donne l'adresse, comme `https://lam.example.org/`, et ajoute votre compte à
la liste des utilisateurs de LAM.

Les autres utilisateurs du domaine ne peuvent pas se connecter à LAM. Ils ne peuvent pas y
changer leur propre mot de passe.

Les noms de menu ci-dessous viennent de l'interface web de LAM. Pour en savoir plus, consultez
le [manuel de LAM](https://www.ldap-account-manager.org/lamcms/documentation).

## Se connecter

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

Ouvrez l'adresse. Choisissez votre nom dans la liste, puis saisissez le mot de passe de votre
compte du domaine.

LAM travaille sur l'annuaire en votre nom. Vous ne pouvez modifier que ce que l'annuaire permet
à votre compte de modifier. Si un enregistrement échoue avec une erreur de permission,
demandez à votre administrateur.

## Utilisateurs

Ouvrez l'onglet **Utilisateurs**. Il liste les comptes du domaine.

Pour créer un utilisateur, cliquez sur **Nouvel utilisateur**. Remplissez les champs, définissez
un mot de passe, puis cliquez sur **Sauvegarder**.

Pour modifier un utilisateur, cliquez sur son nom, changez les champs, puis cliquez sur **Sauvegarder**.

Pour réinitialiser un mot de passe, ouvrez l'utilisateur, puis utilisez
**Définir le mot de passe**. Communiquez le nouveau mot de passe à l'utilisateur de façon sûre.

Pour supprimer un utilisateur, sélectionnez-le dans la liste, puis cliquez sur
**Supprimer les utilisateurs sélectionnés**. Cette action est irréversible.

## Groupes

Ouvrez l'onglet **Groupes**. Créez, modifiez ou supprimez un groupe de la même façon. Pour
ajouter un utilisateur à un groupe, ouvrez le groupe, puis ajoutez l'utilisateur à ses membres.
Vous pouvez aussi le faire depuis l'utilisateur.

## Ordinateurs

Sur un domaine Active Directory, l'onglet **Machines** liste les ordinateurs joints au domaine.

## Avant de modifier beaucoup de comptes

LAM écrit directement dans le domaine utilisateur. Toutes les applications de l'entreprise qui
utilisent le domaine voient la modification immédiatement : mail, fichiers, messagerie
instantanée. Une mauvaise modification peut bloquer l'accès à des personnes. Demandez à votre
administrateur une sauvegarde du domaine avant des modifications importantes.

## Se déconnecter

Cliquez sur **Déconnexion** en haut à droite. Fermez le navigateur sur un ordinateur partagé.
