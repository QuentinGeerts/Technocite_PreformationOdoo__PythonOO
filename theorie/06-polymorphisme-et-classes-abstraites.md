# Polymorphisme et classes abstraites

> Démos : [`demo06-polymorphisme`](../demonstrations/demo06-polymorphisme) · [`demo07-abstract`](../demonstrations/demo07-abstract)

Le polymorphisme permet d'écrire un seul code (`forme.aire()`) qui fonctionne avec des objets de types différents, chacun réagissant à sa manière. Les classes abstraites imposent aux classes filles d'implémenter certaines méthodes.

## Polymorphisme par héritage

**Définition** — Plusieurs classes filles redéfinissent la même méthode du parent. Un même appel produit alors un comportement différent selon le type réel de l'objet.

**Syntaxe**

```python
import math

class Forme:
    def aire(self) -> float:
        return 0.0

    def decrire(self) -> str:
        return f"{type(self).__name__} aire = {self.aire()}"

class Cercle(Forme):
    def __init__(self, rayon: float) -> None:
        self.rayon = rayon

    def aire(self) -> float:
        return math.pi * self.rayon ** 2

class Rectangle(Forme):
    def __init__(self, largeur: float, hauteur: float) -> None:
        self.largeur = largeur
        self.hauteur = hauteur

    def aire(self) -> float:
        return self.largeur * self.hauteur

formes: list[Forme] = [Cercle(1), Rectangle(3, 4)]
for forme in formes:
    print(forme.decrire())   # même appel, résultats différents
```

**À retenir**

- `decrire()` est écrite une seule fois dans `Forme`, mais `self.aire()` appelle la version de la classe réelle de l'objet.
- Une fille qui oublie de redéfinir la méthode reçoit silencieusement celle du parent (`Triangle` → aire `0.0`) : les classes abstraites évitent ce piège.

📚 [Python – Classes : héritage](https://docs.python.org/fr/3/tutorial/classes.html#inheritance)

## Duck typing

**Définition** — « Si ça marche comme un canard et que ça cancane comme un canard, c'est un canard. » Python ne vérifie pas le type d'un objet, seulement qu'il possède la méthode appelée. Des classes **sans lien d'héritage** peuvent donc être utilisées de la même façon.

**Syntaxe**

```python
class Canard:
    def parler(self) -> str:
        return "Coin-coin"

class Robot:
    def parler(self) -> str:
        return "Bip bop"

def faire_parler(x) -> None:
    print(x.parler())

for x in [Canard(), Robot()]:
    faire_parler(x)
```

**À retenir**

- Un objet sans la méthode attendue lève une `AttributeError` au moment de l'appel (`Jarod().parler()`).
- Les fonctions natives fonctionnent aussi ainsi : `len()` appelle `__len__`, `for` appelle `__iter__`, quelle que soit la classe.

📚 [Python – Glossaire : duck-typing](https://docs.python.org/fr/3/glossary.html#term-duck-typing)

## Classes abstraites (`ABC`, `@abstractmethod`)

**Définition** — Une classe abstraite sert de **modèle** : elle ne peut pas être instanciée et déclare des méthodes abstraites que chaque classe fille **doit** implémenter.

**Syntaxe**

```python
from abc import ABC, abstractmethod

class Animal(ABC):
    def __init__(self, nom: str) -> None:
        self.nom = nom

    @abstractmethod
    def crier(self) -> str: ...

class Chien(Animal):
    def crier(self) -> str:
        return "Wouaf!"

class Poisson(Animal):
    pass   # crier() n'est pas implémentée

chien = Chien("Snoopy")    # OK
Animal("Générique")        # TypeError : classe abstraite
Poisson("Dory")            # TypeError : méthode abstraite manquante
```

**À retenir**

- La classe hérite de `ABC` et marque ses méthodes obligatoires avec `@abstractmethod`.
- L'erreur arrive **à l'instanciation** (`TypeError`), pas à l'appel de la méthode : on la détecte tôt.
- Une classe abstraite peut contenir du code concret (`__init__`, méthodes communes).
- `Classe.__abstractmethods__` liste les méthodes encore à implémenter.

**💡 Astuces** — Le corps `...` (*Ellipsis*) ou `pass` suffit pour une méthode abstraite : elle ne sera jamais exécutée telle quelle.

📚 [Python – `abc` : classes de base abstraites](https://docs.python.org/fr/3/library/abc.html)
