# Projet : des dingueries

## Objectif global

Le Projet DevOps vous permet de tarvailler et mobiliser vos compétences concernant les différents aspects impactés, qu'il s'agissent des éléments techniques ou humains.

Le travail en équipe est nécessaire, avec une responsabilité individuelle.
Il doit être aisé de voir qui a fait quoi à quel moment.

> [!Note]
> Sur ces bases, l'usage de l'IA est contreproductif;
> rien ne vous empêche dans les faits d'en user,
> mais la quantité et la qualité du code généré va amener
> majoritairement du retard et des refonts sur vos projets,
> sans plus-value particulière.

La mise en place d'outils d'automatisation intelligente (et non d'automatisation pure et stupide)
est attendue (CI/CD, tests unitaires, vérification de code coverage..) tout comme la mise en place
d'un cadre de travail commun.

## Contexte

L'objectif de l'application est de mettre en place un outil de partage de "dingueries", des citations "folles" ou simplement marquantes, entendues autour.

Un exemple classique serait "Je ne dirais pas que c'est un échec, ça n'a pas marché."
ou encore "D'un point de vue d'allocation mondiale, c'est en fait assez terrible que tout le monde ait une part de l'offre limitée mondiale de DRAM dans son propre ordinateur et qu'elle ne soit utilisée que 5 % du temps.".

Une dinguerie a un auteur (obligatoire - qui a fait ou dit cette dinguerie), une date (optionnelle), et un texte contextuelle (optionnel également).

Pour créer ou modifier une dinguerie, il faut posséder un compte sur l'application : on doit donc gérer les comptes !

Il est possible, programmatiquement uniquement, de "promouvoir" un compte utilisateur en compte administrateur.
Un administrateur a le pouvoir de bloquer les comptes non-administrateurs ainsi que de masquer des dingueries, et de supprimer des dingueries bloquées.

Une procédure doit permettre l'exécution d'un processus de retrait RGPD des informations pour un utilisateur donné, ainsi que la sortie des informations concernées.

On doit pouvoir voter (+/- 1) sur une dinguerie sans compte. On retiendra certaines informations permettant d'identifier plus ou moins uniquement le compte ayant voté.

Pour chaque dinguerie, en plus de ses informations propres, on affichera le compteur de votes.

La page d'accueil affichera :
- les 5 dernières dingueries
- les 5 dingueries récemment enregistrées avec un fort taux de vote
- les 5 dingueries les plus populaires de tous les temps

## Technique

Certains critères techniques sont forcés :
- le découpage de l'application doit se faire à minima entre le front et le back (il est possible de redécouper le back en services)
- l'usage du framework FastAPI pour la partie Back est obligatoire
- l'usage de framework React pour la partie Front est obligatoire
- l'ajout de tests unitaires est obligatoire (les tests fonctionnels, eux, sont optionnels)
- l'ensemble du projet doit pouvoir être déployé dans un ou plusieurs conteneurs
- le projet doit faire usage de la CI pour permettre les tests automatisés
- le projet (donc ses dépôts) doit être hébergé sur Github. Vous devez ajouter tous les membres de votre équipe ainsi que votre enseignant `esirem-chassel` sur les dépôts Github

> [!Warning]
> Réflechissez fortement aux implications techniques quant aux éléments de contexte vis-à-vis de la philosophie DevOps et de ses principes.
> Relisez les 12 facteurs DevOps par exemple !

## Evaluation

L'évaluation sera réalisée quant à l'usage des techniques DevOps vues en cours, qu'il s'agisse d'outils techniques (Git, CI/CD, tests...) ou de méthodologie (XP, STUM...).

De la documentation et des preuves de travail sont attendues (CR de STUM, visualisation d'évolution du backlog, etc.).
