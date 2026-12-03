# TD2 : GitHub Action, Issue & Pull Request.

*Note : Ce TD est repris des activités de Jérôme Massard, Ingénieur Cloud chez KIOWY*

> [!Important]
> Ce TD est à réaliser en équipe de deux ou trois membres.
> **Les "équipes solo" sont strictement interdites.**

Dans ce TD, vous allez apprendre à manipuler une dépôt de code source avec l'outil Git :

* Créer un dépôt sur GitHub
* Documenter un dépôt via `README.md`
* Créer une Issue.
* Proposer un changement via Pull Request.
* Créer des GitHub actions dans le dossier `.github/workflows/*.yaml`

Le but est de vous faire collaborer dans la réalisation de ce TD et des suivants.
L’équité des modifications sur le dépôt font partie de la note.

---

## Poser les bases du projet.

> Pour commencer à collaborer, il nous faut un dépôt !

Créez un nouveau dépôt **privé** sur le GitHub d’un des membres de l'équipe :

1. L’heure du choix le plus difficile, celui du nom ! Choisissez un nom pour votre dépôt, soyez créatif ce dépôt va accueillir le projet !
Pas de panique, vous pourrez changer le nom plus tard si vous en ressentez le besoin dans les paramètres du dépôt. Ce nom doit être spécifié en snake_case et devra être préfixé avec `4A-devops-td2-`
2. Ajoutez tous les membres de l'équipe en tant que collaborateurs.
3. Ajoutez-moi en tant que collaborateur. `esirem-chassel`

> [!Caution]
> Change le nom d'un dépôt a de fortes conséquences.
> Tous les liens vers l'ancien dépôt deviennent invalides.
> Cela signifie toutes les invitations, mais aussi tous les clones, bref tous les remotes ajoutés vers l'ancienne URI.
> Si vous avez besoin de renommer votre dépôt, faites-le au plus tôt !

## Documenter le dépôt

Maintenant, initions les bonnes pratiques :

1. Créer un fichier README.md à la racine du projet.
2. Rédiger une première ébauche de README dans ce fichier avec :

* Le prénom et nom de chacun d’entre vous.
* Votre spécialité - à savoir votre intérêt principal.
* Un lien vers votre compte GitHub.
* Insérer une image via `!` en donnant le lien vers l’image de votre choix.
* Terminer par une section de premier niveau (hors titre) “Statuts actions”.

> [!TIP]
> Besoins d’aides ?
> * [Documentation Markdown pour Github](https://docs.github.com/fr/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
> * [Des auteurs de Markdown, de la documentation](https://daringfireball.net/projects/markdown/syntax)
> * [Markdown Cheat Sheet](https://www.markdownguide.org/cheat-sheet/)

## Automatiser votre dépôt

Implémenter et tester dans le dossier `.github/workflows/` :

* Une action "Automated" qui se déclenche à **chaque push** pour exécuter echo "New push !".
* Une action "Moon" qui se déclenche **sur commande manuel** pour exécuter une commande curl sur l’adresse `wttr.in/Moon` via une Action du marketplace.
* Une action "Hello PR" nommé `Hello PR` qui se déclenche à **chaque Pull Request** avec un job `build`.

### Étape du job `build`
1. Utiliser `actions/checkout@v3` (pour accéder au code).
2. Utiliser `actions/setup-python@v4` (pour installer python).
3. Exécuter la commande `python main.py`.
4. Créer un script python pour écrire sur la sortie standard "Hello there !".

> [!TIP]
> Utilisez l’éditeur d’action dans GitHub.
> Aidez-vous du marketplace Github Action à droite de l’éditeur dans GitHub.

## Proposition

Créer une **PR** pour proposer un changement dans les GitHub Actions.

>[!important]
> Ajoutez-moi à cette PR en tant qu'`Reviewer`.

## Validation

Pour finir, utiliser les **issues** GitHub pour **me communiquer** que vous avez terminé ce TD en créant une issue de type `documentation` sur votre dépôt.

Collez dans un bloc de code le resultat de l'action "Moon".

>[!important]
> Ajoutez-moi à cette issues en tant que `Assignee`.



