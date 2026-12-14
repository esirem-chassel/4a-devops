#TD3 : TDD

## 0. Contexte

On souhaite développer un petit utilitaire Python permettant de résoudre des équations du second degré de la forme :

\[
ax^2 + bx + c = 0
\]

L'utilitaire devra déterminer les racines réelles de l'équation, en tenant compte des différents cas mathématiques possibles.

L'objectif n'est pas simplement d'obtenir un programme fonctionnel : nous allons le construire progressivement en appliquant une démarche TDD.

L'ensemble des principes DevOps doit également être appliqué.

Le projet est solo et l'usage d'Intelligences Artificielles est fortement déconseillé.

---

## 1. Mise en place de l'environnement

### 1.1. Prérequis

Vous devez disposer de :

- Python 3.10 ou supérieur
- Git
- `pip`
- VSC

Nous utiliserons `pytest` pour exécuter les tests.

**Comment mettriez-vous en place votre environnement ?**

<details>
  <summary>Des pistes</summary>

Plusieurs réponses sont envisageables, parmi `uv`.

La réponse la plus simple et accessible est l'usage manuel de `venv` et d'un fichier `requirements.txt`.

Pour rappel :

**Créer un venv**

`py -m venv .venv`

**Activer un venv**

Linux/Bash : `source .venv/bin/activate` ou `source .venv/Scripts/activate`  
Windows : `.venv/Scripts/activate.ps1` après avoir [autorisé les scripts non-signés](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-7.6)

**Une fois le venv activé, installer tous les éléments nécessaires listés dans le `requirements.txt`**

`pip install -r requirements.txt`

  
</details>

Détaillez bien votre projet avec un `README.md` ainsi qu'un `INSTALL.md`.

### 1.2. Organisation du projet

Créez un répertoire de projet avec l'organisation suivante :

```text
quadratic-solver/
├── .gitignore
├── quadratic.py
├── tests/
│   └── test_quadratic.py
├── INSTALL.md
└── README.md
```

Le fichier `quadratic.py` contiendra l'implémentation de notre utilitaire.

Le fichier `tests/test_quadratic.py` contiendra les tests automatisés.

### 1.3. Première vérification

Créez le fichier `tests/test_quadratic.py` et ajoutez-y :

```python
def test_environment():
    assert True
```

Exécutez les tests :

```bash
pytest -v
```

Vérifiez que le test est détecté et exécuté correctement.

---

## 2. Découverte du TDD : le cycle Red - Green - Refactor

Le TDD repose sur un cycle de développement court et répétitif.

Chaque nouvelle fonctionnalité est développée en suivant trois étapes.

### 2.1. Red : Écrire un test qui échoue

Avant d'écrire le code correspondant à une fonctionnalité, on écrit un test qui décrit le comportement attendu.

Ce test __doit échouer__, car la fonctionnalité n'existe pas encore.

Cette étape permet notamment de vérifier que le test est pertinent et qu'il détecte effectivement l'absence du comportement attendu.

### 2.2. Green : Faire réussir le test

On écrit ensuite le minimum de code nécessaire pour faire réussir le test.

Il n'est pas nécessaire de chercher immédiatement une solution parfaite ou générique.

L'objectif est simplement de satisfaire le comportement spécifié par le test.

### 2.3. Refactor : Améliorer le code

Une fois le test réussi, on doit améliorer la structure du code :

- supprimer les duplications
- améliorer les noms de variables
- simplifier les traitements
- améliorer la lisibilité
- factoriser les fonctionnalités communes

Les tests doivent toujours réussir après cette étape.

### 2.4. CI/CD

Il est temps de mettre en place la CI/CD.
Sur votre dépôt Github, activez un job de lancement des tests unitaires via l'ajout du fichier adéquat.

<details>
  <summary>Bloqué, genre pour de vrai ?</summary>

Le fichier à ajouter se situe (pour rappel) dans `.github/workflows` et est souvent au format YAML.
Exemple basique :

```yml
name: Tests Python

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  tests:
    runs-on: ubuntu-latest

    steps:
      # Récupération du dépôt
      - name: Checkout repository
        uses: actions/checkout@v4

      # Installation de Python
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      # Installation des dépendances
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      # Exécution des tests
      - name: Run tests
        run: pytest -v
```
  
</details>

> [!Tip]
> Pourquoi ne pas inclure les venv sur la CI/CD ?
> Parce que l'exécution via un runner se fait généralement sur Docker;
> L'environnement étant déjà "jetable" et spécifique, pas besoin de créer un environnement virtuel.

---

## 3. Application

Pour chacune des fonctionnalités suivantes, appliquez systématiquement le cycle :

1. Écrire un nouveau test.
2. Exécuter les tests et observer l'échec.
3. Écrire le code minimal nécessaire.
4. Exécuter à nouveau les tests.
5. Refactoriser si nécessaire.
6. Vérifier que tous les tests réussissent.

> [!Warning]
> Ne commencez pas par écrire l'intégralité de la fonction de résolution.
> Le principe du TDD est précisément de construire progressivement le programme à partir des comportements attendus.

**Chaque étape doit suivre les principes du DevOps; ainsi chaque sous-partie (3.1, 3.2...) doit donner naissance à une branche, et votre CI/CD doit vérifier vos tests.**

### 3.1 Résoudre une équation avec deux racines réelles

Considérons l'équation :

\[
x^2 - 3x + 2 = 0
\]

Son discriminant vaut :

\[
\Delta = b^2 - 4ac = 9 - 8 = 1
\]

Elle possède deux racines réelles distinctes :

\[
x_1 = 1 \qquad x_2 = 2
\]

#### 3.1.1. Spécification

Nous souhaitons disposer d'une fonction :

```python
solve(a, b, c)
```

Elle reçoit les trois coefficients de l'équation et retourne les deux racines réelles.

Pour le moment, nous considérons uniquement les équations possédant deux racines réelles distinctes.

#### 3.1.2. Écrire le premier test

Dans `tests/test_quadratic.py`, écrivez un test vérifiant que :

```python
solve(1, -3, 2)
```

retourne les deux racines attendues.

Vous pouvez utiliser `pytest.approx` pour comparer les nombres flottants.

Exemple :

```python
import pytest

from quadratic import solve


def test_two_distinct_real_roots():
    roots = solve(1, -3, 2)

    assert roots == pytest.approx((1.0, 2.0))
```

Exécutez le test.

Observez l'erreur obtenue : le module ou la fonction n'existe pas encore.

#### 3.1.3. Implémentation

Créez maintenant le fichier `quadratic.py`.

Implémentez uniquement le comportement nécessaire pour faire réussir le test.

Ne cherchez pas encore à traiter les autres cas.

**Pourquoi est-il intéressant de commencer par un cas simple plutôt que d'implémenter immédiatement toutes les possibilités mathématiques ?**

---

### 3.2. Une racine réelle double

Considérons maintenant :

\[
x^2 - 4x + 4 = 0
\]

Son discriminant vaut :

\[
\Delta = 16 - 16 = 0
\]

L'équation possède une racine réelle double :

\[
x = 2
\]

#### 3.2.1. Travail demandé

Écrivez un test vérifiant que :

```python
solve(1, -4, 4)
```

retourne une seule racine réelle, de valeur `2.0`.

Le résultat attendu est un tuple contenant une seule valeur :

```python
(2.0,)
```

Suivez le cycle Red - Green - Refactor.

#### 3.2.2. Questions

**Quelle condition mathématique permet de détecter une racine double ?**

**Pourquoi est-il préférable de représenter une racine double par une seule valeur plutôt que par deux valeurs identiques ?**

**Votre implémentation actuelle distingue-t-elle correctement ce cas du cas de deux racines distinctes ?**

---

### 3.3. Absence de racine réelle

Considérons l'équation :

\[
x^2 + x + 1 = 0
\]

Son discriminant vaut :

\[
\Delta = 1 - 4 = -3
\]

L'équation ne possède aucune racine réelle.

#### 3.3.1 Spécification

Lorsque le discriminant est négatif, la fonction `solve` devra retourner un tuple vide :

```python
()
```

#### 3.3.2. Travail demandé

Écrivez un test vérifiant le comportement suivant :

```python
solve(1, 1, 1)
```

doit retourner un tuple vide.

Complétez ensuite l'implémentation en suivant le cycle TDD.

#### 3.3.3. Questions

**Quelle condition permet de détecter l'absence de racine réelle ?**

**Pourquoi est-il préférable de retourner un résultat vide plutôt que de retourner une valeur arbitraire ?**

---

### 3.4. Cas dégénérés

Jusqu'à présent, nous avons considéré que le coefficient `a` était non nul.

Mais que se passe-t-il lorsque :

\[
a = 0
\]

L'équation n'est alors plus du second degré :

\[
bx + c = 0
\]

Il faut distinguer plusieurs situations.

#### Cas A : une équation du premier degré

\[
2x - 6 = 0
\]

Elle possède une unique solution :

\[
x = 3
\]

#### Cas B : une équation impossible

\[
0x + 5 = 0
\]

Elle ne possède aucune solution.

#### Cas C : une équation indéterminée

\[
0x + 0 = 0
\]

Tous les nombres réels sont solutions.

#### 3.4.1 Nouvelle spécification

Nous souhaitons compléter le comportement de `solve` :

| Situation | Résultat attendu |
|---|---|
| `a != 0` | Résolution du second degré |
| `a == 0` et `b != 0` | Tuple contenant l'unique solution |
| `a == 0`, `b == 0`, `c != 0` | Tuple vide |
| `a == 0`, `b == 0`, `c == 0` | Exception `ValueError` |

Pour le dernier cas, nous choisissons de lever une exception, car l'équation possède une infinité de solutions et ne peut pas être représentée par un tuple fini de racines.

#### 3.4.2. Travail demandé

Écrivez un test pour chacune des situations suivantes :

```python
solve(0, 2, -6)
solve(0, 0, 5)
solve(0, 0, 0)
```

Pour le dernier cas, utilisez `pytest.raises` :

```python
def test_indeterminate_equation():
    with pytest.raises(ValueError):
        solve(0, 0, 0)
```

Complétez votre implémentation.

**Pourquoi est-il important de tester explicitement les cas dégénérés ?**

**Pourquoi ne faut-il pas tenter de calculer le discriminant et les racines avant d'avoir vérifié que `a` est non nul ?**

---

### 3.5. Validation des entrées

Notre fonction reçoit trois coefficients.

Nous souhaitons maintenant éviter qu'elle accepte des valeurs qui ne correspondent pas à des coefficients numériques.

#### 3.5.1. Spécification

La fonction devra accepter les entiers et les nombres flottants.

Elle devra refuser :

- les chaînes de caractères ;
- les listes ;
- les valeurs `None` ;
- les valeurs booléennes.

Dans ces situations, elle devra lever une exception `TypeError`.

Exemples :

```python
solve("1", 2, 3)
solve(None, 2, 3)
solve([1], 2, 3)
solve(True, 2, 3)
```

#### 3.5.2. Travail demandé

Écrivez des tests permettant de vérifier ces comportements.

Utilisez `pytest.raises(TypeError)` pour vérifier qu'une exception est levée.

Complétez ensuite votre fonction.

> [!Caution]
> En Python, `bool` est une sous-classe de `int`.
> Une simple vérification avec `isinstance(value, (int, float))` ne suffit donc pas à exclure les booléens.

#### 3.5.3. Question

**Quelle différence faites-vous entre une erreur de type (`TypeError`) et une erreur de valeur (`ValueError`) ?**

---

### 3.6. Nombres flottants et précision

Les calculs numériques peuvent introduire des erreurs d'arrondi.

Considérons :

\[
x^2 - 0.3x + 0.02 = 0
\]

Les deux racines attendues sont :

\[
x_1 = 0.1 \qquad x_2 = 0.2
\]

#### 3.6.1. Travail demandé

Écrivez un test vérifiant que votre fonction retourne les deux racines attendues.

Utilisez `pytest.approx` plutôt qu'une comparaison stricte avec `==`.

Exemple :

```python
def test_float_coefficients():
    roots = solve(1.0, -0.3, 0.02)

    assert roots == pytest.approx((0.1, 0.2))
```

#### 3.6.2. Cas limite supplémentaire

Testez également une équation dont les coefficients sont très petits ou très grands.

Par exemple :

```python
solve(1e-8, -3e-8, 2e-8)
```

Comparez les résultats avec ceux attendus.

**Pourquoi une comparaison stricte de nombres flottants peut-elle provoquer des échecs de tests alors que les résultats sont mathématiquement corrects ?**

---

### 3.7. Refactorisation et qualité du code

À ce stade, votre fonction devrait gérer les différents cas de résolution.

Vous allez maintenant examiner la qualité de votre implémentation.

#### 3.7.1. Travail demandé

Refactorisez votre code en tenant compte des points suivants :

- utiliser des noms de variables explicites (`discriminant`, `root`, etc.)
- éviter les duplications
- séparer clairement la validation des paramètres et le calcul
- limiter les imbrications conditionnelles
- documenter la fonction avec une docstring
- conserver une interface simple

Vous pouvez notamment envisager de créer une fonction privée :

```python
def _validate_coefficients(a, b, c):
    ...
```

Cette fonction sera chargée de vérifier les types des coefficients.

#### 3.7.2. Vérification

Après chaque modification, exécutez :

```bash
pytest -v
```

Tous les tests précédemment écrits doivent continuer à réussir.

**Pourquoi est-il important de conserver une suite de tests automatisés pendant une refactorisation ?**

**Quelle différence faites-vous entre une refactorisation et l'ajout d'une nouvelle fonctionnalité ?**
