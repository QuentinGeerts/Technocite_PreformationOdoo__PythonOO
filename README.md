# Python orienté objet – Préformation Odoo

> Démonstrations commentées, énoncés et corrections d'exercices du module **Python orienté objet** de la **préformation Odoo** chez **Technocité** (octobre 2026).

![Python](https://img.shields.io/badge/Python-3.14%2B-3776AB?logo=python&logoColor=white)
![POO](https://img.shields.io/badge/paradigme-orient%C3%A9%20objet-informational)

---

## 🎯 Objectifs

À la fin de ce module, l'apprenant est capable de :

- concevoir des **classes** et protéger leurs données (**encapsulation**, `@property`) ;
- personnaliser le comportement des objets avec le **data model** (`__str__`, `__eq__`, `__add__`, `__len__`, `__enter__`…) ;
- réutiliser du code avec l'**héritage**, simple comme multiple (MRO, `super()` coopératif, mixins) ;
- exploiter le **polymorphisme** et les **classes abstraites** ;
- choisir entre **héritage**, **composition** et **agrégation** ;
- écrire des classes concises avec les **dataclasses** ;
- gérer les erreurs avec les **exceptions**, dont des exceptions personnalisées.

Ces notions sont la base du développement de modules **Odoo**, dont les modèles sont des classes Python.

## 📋 Prérequis

- Les bases de Python : variables, conditions, boucles, fonctions, listes et dictionnaires.
- [Python 3.14 ou plus récent](https://www.python.org/downloads/). Certains fichiers annotent un type avec une classe définie plus loin (par exemple `def acheter(self, maison: Maison)`), ce que seul Python 3.14 accepte sans import supplémentaire, grâce à l'évaluation différée des annotations. Avec une version antérieure, ajoute `from __future__ import annotations` en première ligne du fichier concerné.
- Un éditeur, par exemple [VS Code](https://code.visualstudio.com/) avec l'extension *Python*.

## 📂 Contenu

```text
Technocite_PreformationOdoo__PythonOO/
├── demonstrations/   → 10 chapitres de démonstrations commentées
├── exercices/        → énoncés (exercices.md) et corrections
└── ressources/       → support de cours et énoncés en PDF
```

### Démonstrations

| Dossier | Notions abordées |
|---|---|
| [`demo01-classes`](./demonstrations/demo01-classes) | Classe, instance, attributs, méthodes, organisation en modules |
| [`demo02-encapsulation`](./demonstrations/demo02-encapsulation) | Attributs privés, `@property` et *setters*, imports et packages (`__init__.py`) |
| [`demo03-data-model`](./demonstrations/demo03-data-model) | Méthodes spéciales : `__init__`, `__str__` / `__repr__`, comparaisons, opérateurs, conteneurs, `__call__`, gestionnaire de contexte (`__enter__` / `__exit__`) |
| [`demo04-heritage`](./demonstrations/demo04-heritage) | Héritage simple, `super().__init__()`, redéfinition, `isinstance` / `issubclass`, héritage multi-niveaux |
| [`demo05-heritage-multiple`](./demonstrations/demo05-heritage-multiple) | Héritage multiple, MRO et conflits, problème du diamant, `super()` coopératif, mixins |
| [`demo06-polymorphisme`](./demonstrations/demo06-polymorphisme) | Polymorphisme par héritage, *duck typing* |
| [`demo07-abstract`](./demonstrations/demo07-abstract) | Classes abstraites avec `ABC` et `@abstractmethod` |
| [`demo08-composition`](./demonstrations/demo08-composition) | Composition, agrégation, héritage vs composition |
| [`demo09-dataclass`](./demonstrations/demo09-dataclass) | `@dataclass`, `field()`, `__post_init__`, `frozen=True`, `order=True` |
| [`demo10-exceptions`](./demonstrations/demo10-exceptions) | `try` / `except` / `else` / `finally`, `raise`, hiérarchie d'exceptions personnalisées |

### Exercices

Les énoncés se trouvent dans [`exercices/exercices.md`](./exercices/exercices.md) et dans le dossier [`ressources/`](./ressources).

| Dossier | Thème | Énoncé |
|---|---|---|
| [`exo02-maison`](./exercices/exo02-maison) | Classes et encapsulation : maison, personne, village | [`exo2_maison.pdf`](./ressources/exo2_maison.pdf) |
| [`exo-composition`](./exercices/exo-composition) | Composition vs agrégation : bons de commande | `exercices.md` – Exercice 2 |
| [`exo-dataclasses`](./exercices/exo-dataclasses) | Data classes : gestion de stock | `exercices.md` – Exercice 3 |
| [`exo-exceptions`](./exercices/exo-exceptions) | Exceptions personnalisées : la banque | `exercices.md` – Exercice 4 |
| — | Énumérations : helpdesk | `exercices.md` – Exercice 5 |

### Ressources

| Fichier | Contenu |
|---|---|
| [`Python - Orienté objet (Bstorm).pdf`](./ressources/Python%20-%20Orient%C3%A9%20objet%20(Bstorm).pdf) | Support de cours (51 pages) |
| [`exo1_ecole.pdf`](./ressources/exo1_ecole.pdf) · [`exo2_maison.pdf`](./ressources/exo2_maison.pdf) | Énoncés : classes et encapsulation |
| [`exo-exercice-heritage.pdf`](./ressources/exo-exercice-heritage.pdf) | Énoncé : héritage |
| [`Exercice Orienté objet - Combat de créature.pdf`](./ressources/Exercice%20Orient%C3%A9%20objet%20-%20Combat%20de%20cr%C3%A9ature.pdf) | Exercice supplémentaire |
| [`Exercice récapitulatif - Csharquarium.pdf`](./ressources/Exercice%20r%C3%A9capitulatif%20-%20Csharquarium.pdf) | Exercice récapitulatif |

<!-- auto:theorie -->
## 📖 Théorie

| Fiche | Thème |
|---|---|
| [`theorie/01-classes-et-encapsulation.md`](./theorie/01-classes-et-encapsulation.md) | Classes et encapsulation |
| [`theorie/03-data-model.md`](./theorie/03-data-model.md) | Data model (méthodes spéciales) |
| [`theorie/04-heritage.md`](./theorie/04-heritage.md) | Héritage simple et multiple |
| [`theorie/06-polymorphisme-et-classes-abstraites.md`](./theorie/06-polymorphisme-et-classes-abstraites.md) | Polymorphisme et classes abstraites |
| [`theorie/08-composition-et-agregation.md`](./theorie/08-composition-et-agregation.md) | Héritage, composition et agrégation |
| [`theorie/09-dataclasses.md`](./theorie/09-dataclasses.md) | Dataclasses |
| [`theorie/10-exceptions.md`](./theorie/10-exceptions.md) | Exceptions |
<!-- /auto:theorie -->

## ▶️ Lancer le code

```bash
git clone https://github.com/QuentinGeerts/Technocite_PreformationOdoo__PythonOO.git
cd Technocite_PreformationOdoo__PythonOO
```

Place-toi **dans le dossier** de la démo ou de l'exercice avant de lancer le script : les imports `from models import …` sont résolus depuis ce dossier.

```bash
# Projet avec un main.py et un package models/
cd demonstrations/demo02-encapsulation
python main.py

# Démo en un seul fichier
cd demonstrations/demo04-heritage
python demo1_heritage_simple.py
```

> ⚠️ Seule exception : `demo03-data-model/demo_call_enter_exit.py` lit `data.txt` avec un chemin relatif à la racine du dépôt. Lance-le depuis la racine :
>
> ```bash
> python demonstrations/demo03-data-model/demo_call_enter_exit.py
> ```

> 💡 Sous Windows, remplace `python` par `py` si nécessaire.

<!-- auto:journal -->
## 🗓️ Journal des séances

| Date | Vu en séance |
|---|---|
| 20 octobre 2026 | Classes, instances, attributs et méthodes, encapsulation (`_protégé`, `__privé`, `@property`), modules et packages ; support : Python – Orienté objet (Bstorm) |
| 21 octobre 2026 | Data model : `__str__` / `__repr__`, `__format__`, comparaisons et `__hash__`, opérateurs, conteneurs, `__call__`, `__enter__` / `__exit__` ; énoncé : classes et encapsulation (école, maison), héritage ; correction : maison |
| 23 octobre 2026 | Héritage simple et multi-niveaux, `super()`, redéfinition, `isinstance` / `issubclass`, héritage multiple (MRO, diamant, `super()` coopératif, mixins), polymorphisme et duck typing ; énoncé : combat de créatures, Csharquarium |
| 27 octobre 2026 | Classes abstraites (`ABC`), composition et agrégation, dataclasses (`field()`, `__post_init__`, `frozen`, `order`) ; énoncé : bons de commande, gestion de stock, banque ; correction : bons de commande |
| 28 octobre 2026 | Exceptions : `try` / `except` / `else` / `finally`, `raise`, exceptions personnalisées ; énoncé : énumérations (helpdesk) ; correction : gestion de stock, banque |
<!-- /auto:journal -->

## 📚 Ressources

- [Tutoriel officiel Python – Les classes](https://docs.python.org/fr/3/tutorial/classes.html)
- [Le modèle de données (méthodes spéciales)](https://docs.python.org/fr/3/reference/datamodel.html)
- [`abc` – Classes de base abstraites](https://docs.python.org/fr/3/library/abc.html)
- [`dataclasses` – Classes de données](https://docs.python.org/fr/3/library/dataclasses.html)
- [Erreurs et exceptions](https://docs.python.org/fr/3/tutorial/errors.html)

## 🏫 Contexte

| | |
|---|---|
| **Organisme** | Technocité |
| **Formation** | Préformation Odoo |
| **Module** | Python orienté objet |
| **Session** | Octobre 2026 |
| **Formateur** | Quentin Geerts |
