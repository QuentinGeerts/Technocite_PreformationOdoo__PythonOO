# Classes et encapsulation

> Démos : [`demo01-classes`](../demonstrations/demo01-classes) · [`demo02-encapsulation`](../demonstrations/demo02-encapsulation)

Une classe décrit un type d'objet : ses données (attributs) et ce qu'il sait faire (méthodes). L'encapsulation protège ensuite ces données pour que l'objet reste toujours dans un état valide. C'est le point de départ de tout le module, et la base des modèles Odoo.

## Classe et instance

**Définition** — Une **classe** est un plan de construction ; une **instance** est un objet concret fabriqué à partir de ce plan. On peut créer autant d'instances qu'on veut, chacune avec ses propres valeurs.

**Syntaxe**

```python
class NomDeLaClasse:
    ...

objet = NomDeLaClasse(arguments)
```

```python
from models.voiture import Voiture

v1 = Voiture()                         # valeurs par défaut
v2 = Voiture("Kia", "Ceed")            # arguments positionnels
v3 = Voiture(modele="Corsa", marque="Opel")  # arguments nommés
```

**À retenir**

- Par convention (PEP 8), le nom d'une classe s'écrit en `PascalCase` (`Voiture`, `CompteBancaire`). Dans `demo02-encapsulation`, les classes s'appellent `compte_bancaire` et `titulaire` : cela fonctionne, mais les exemples de cette fiche suivent la convention.
- Chaque appel `Voiture(...)` crée un **nouvel** objet, indépendant des autres.
- Sans méthode `__str__`, `print(v1)` affiche seulement l'adresse mémoire de l'objet (voir la fiche [data model](./03-data-model.md)).

📚 [Python – Classes : objets classe](https://docs.python.org/fr/3/tutorial/classes.html#class-objects)

## Constructeur `__init__` et attributs

**Définition** — `__init__` est appelée automatiquement à la création de l'objet. Elle reçoit l'objet en cours de création (`self`) et initialise ses **attributs** : les données propres à chaque instance.

**Syntaxe**

```python
class Voiture:
    def __init__(self, marque: str = "", modele: str = "",
                 type_carburant: str = "Diesel", kilometrage: int = 0) -> None:
        self.marque = marque
        self.modele = modele
        self.type_carburant = type_carburant
        self.kilometrage = kilometrage
```

**À retenir**

- `self` est toujours le premier paramètre ; on ne le passe pas à l'appel (`Voiture("Kia")`).
- Un attribut se crée en lui assignant une valeur : `self.marque = marque`.
- Les valeurs par défaut rendent des paramètres facultatifs.
- On peut modifier un attribut public depuis l'extérieur : `v1.marque = "Volvo"`.

📚 [Python – Classes : objets instance](https://docs.python.org/fr/3/tutorial/classes.html#instance-objects)

## Méthodes

**Définition** — Une méthode est une fonction définie dans la classe. Elle agit sur l'objet à travers `self` : elle peut lire ou modifier ses attributs.

**Syntaxe**

```python
class Voiture:
    def rouler(self, distance: int) -> None:
        self.kilometrage += distance

    def se_decrire(self) -> str:
        return f"Voiture {self.marque} {self.modele} avec {self.kilometrage} km."

v4 = Voiture("Fiat", "Punto", kilometrage=2136)
v4.rouler(70)
print(v4.se_decrire())
```

**À retenir**

- L'appel `v4.rouler(70)` équivaut à `Voiture.rouler(v4, 70)` : Python passe l'objet en `self`.
- Une méthode qui retourne une chaîne (`se_decrire`) est plus réutilisable qu'une méthode qui l'affiche directement.

**💡 Astuces** — Documentez vos méthodes avec une *docstring* (`"""…"""`) : l'éditeur l'affiche au survol.

📚 [Python – Classes : objets méthode](https://docs.python.org/fr/3/tutorial/classes.html#method-objects)

## Attributs protégés et privés

**Définition** — Python n'a pas de vrai mot-clé `private`. On signale le niveau d'accès par le nom : `_attribut` (protégé, « ne pas toucher de l'extérieur ») et `__attribut` (privé, renommé par Python pour être difficile d'accès).

**Syntaxe**

```python
class CompteBancaire:
    def __init__(self, titulaire, solde_initial: float = 0) -> None:
        self.titulaire = titulaire          # public
        self._solde = solde_initial         # protégé
        self.__historique: list[str] = []   # privé

    def __ajouter_transaction(self, description: str) -> None:  # méthode privée
        self.__historique.append(description)
```

**À retenir**

- `_solde` reste accessible (`c1._solde`) : c'est une **convention**, à respecter.
- `c1.__historique` lève une `AttributeError` : Python a renommé l'attribut en `_CompteBancaire__historique` (*name mangling*).
- Une méthode peut aussi être privée (`__ajouter_transaction`) : elle n'est utilisée que par la classe.
- Pour donner accès à une donnée privée sans l'exposer, retournez une **copie** : `return list(self.__historique)`.
- Les méthodes publiques valident les données et lèvent une erreur si besoin (`raise ValueError("Solde insuffisant.")`).

📚 [Python – Classes : variables privées](https://docs.python.org/fr/3/tutorial/classes.html#private-variables)

## Propriétés (`@property` et `setter`)

**Définition** — Une propriété ressemble à un attribut pour l'utilisateur (`t.nom`), mais appelle en réalité une méthode : un *getter* pour la lecture, un *setter* pour l'écriture. Elle permet de contrôler l'accès à un attribut privé.

**Syntaxe**

```python
class Titulaire:
    def __init__(self, nom: str, prenom: str) -> None:
        self.__nom = nom
        self.__prenom = prenom

    @property
    def nom(self) -> str:              # getter
        return self.__nom

    @nom.setter
    def nom(self, nouveau_nom: str) -> None:   # setter
        self.__nom = nouveau_nom

    # Variante sans décorateur
    def get_prenom(self) -> str:
        return self.__prenom

    def set_prenom(self, nouveau_prenom: str) -> None:
        self.__prenom = nouveau_prenom

    prenom = property(get_prenom, set_prenom)

t = Titulaire("Geerts", "Quentin")
print(t.nom)      # appelle le getter
t.nom = "Dupont"  # appelle le setter
```

**À retenir**

- Sans `setter`, la propriété est en **lecture seule** : `t.nom = …` lève une `AttributeError`.
- Le setter est l'endroit idéal pour valider la nouvelle valeur.
- `property(get, set)` et `@property` font la même chose ; la forme avec décorateur est la plus courante.

📚 [Python – Fonctions natives : `property`](https://docs.python.org/fr/3/library/functions.html#property)

## Modules, packages et imports

**Définition** — Un **module** est un fichier `.py` ; un **package** est un dossier de modules, souvent avec un fichier `__init__.py`. Séparer les classes dans un dossier `models/` garde `main.py` lisible.

**Syntaxe**

```python
# models/__init__.py
from .compte_bancaire import CompteBancaire
from .titulaire import Titulaire

__all__ = ["CompteBancaire", "Titulaire"]

# main.py
from models import Titulaire, CompteBancaire
```

```python
# Code exécuté seulement quand on lance le fichier directement
if __name__ == '__main__':
    t = Titulaire('Test', 'Test')
```

**À retenir**

- `__init__.py` permet d'importer directement depuis le package (`from models import …`) au lieu de `from models.titulaire import …`.
- `from .titulaire import …` (avec un point) = import **relatif**, depuis le même package.
- `__all__` liste ce qu'exporte `from models import *`.
- Lancez le script depuis le dossier de la démo, sinon `models` est introuvable (`ModuleNotFoundError`).

📚 [Python – Modules : les paquets](https://docs.python.org/fr/3/tutorial/modules.html#packages)
