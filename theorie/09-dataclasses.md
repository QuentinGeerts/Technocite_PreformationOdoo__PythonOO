# Dataclasses

> Démo : [`demo09-dataclass`](../demonstrations/demo09-dataclass)

Le décorateur `@dataclass` génère automatiquement le code répétitif d'une classe qui sert surtout à stocker des données : `__init__`, `__repr__`, `__eq__`… On écrit seulement la liste des champs.

## `@dataclass`

**Définition** — À partir des attributs annotés (`x: float`), `@dataclass` écrit pour nous le constructeur, l'affichage et la comparaison par contenu.

**Syntaxe**

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float
    z: float = 0.0          # valeur par défaut

    def distance_origine(self) -> float:
        return (self.x ** 2 + self.y ** 2 + self.z ** 2) ** 0.5

p = Point(2, 5)                         # __init__ généré
print(p)                                # Point(x=2, y=5, z=0.0) : __repr__ généré
print(Point(1, 2, 3) == Point(1, 2, 3)) # True : __eq__ généré
```

**À retenir**

- Chaque champ **doit** avoir une annotation de type ; c'est elle qui le déclare.
- Les champs avec valeur par défaut viennent **après** ceux sans valeur par défaut.
- Les annotations ne sont **pas vérifiées** : `Point("a", "b")` est accepté. Pour valider, utilisez `__post_init__`.
- On peut toujours ajouter ses propres méthodes.

📚 [Python – `dataclasses` : classes de données](https://docs.python.org/fr/3/library/dataclasses.html)

## `field()`

**Définition** — `field()` personnalise un champ : valeur par défaut calculée, exclusion de la comparaison, de l'affichage ou du constructeur.

**Syntaxe**

```python
from dataclasses import dataclass, field
from datetime import datetime

@dataclass
class Commande:
    client: str
    articles: list[str] = field(default_factory=list)
    cree_le: datetime = field(default_factory=datetime.now, compare=False, repr=False)
    remise: float = 0.0
    total: float = field(init=False, default=0.0)
```

**À retenir**

- Une liste par défaut s'écrit `field(default_factory=list)`, jamais `= []` (refusé par `@dataclass` : la même liste serait partagée par tous les objets).
- `compare=False` : champ ignoré par `==` ; `repr=False` : absent de l'affichage ; `init=False` : absent du constructeur.

📚 [Python – `dataclasses` : `field()`](https://docs.python.org/fr/3/library/dataclasses.html#dataclasses.field)

## `__post_init__`

**Définition** — Méthode appelée automatiquement **à la fin** du `__init__` généré. On y place la validation et la mise en forme des données.

**Syntaxe**

```python
@dataclass
class Commande:
    client: str
    remise: float = 0.0

    def __post_init__(self) -> None:
        if not 0 <= self.remise <= 1:
            raise ValueError(f"Remise invalide: {self.remise}")
        self.client = self.client.strip().capitalize()

Commande("    quENtin     ", remise=0.5)   # client = "Quentin"
```

**À retenir**

- Ne réécrivez pas `__init__` dans une dataclass : utilisez `__post_init__`.
- Lever une exception dans `__post_init__` empêche la création d'un objet invalide.

📚 [Python – `dataclasses` : traitement post-initialisation](https://docs.python.org/fr/3/library/dataclasses.html#post-init-processing)

## Attributs de classe (`ClassVar`)

**Définition** — Une constante partagée par toutes les instances (taux de TVA…) ne doit pas devenir un champ. On la déclare **sans annotation** ou avec l'annotation `ClassVar`.

**Syntaxe**

```python
from typing import ClassVar

@dataclass
class Commande:
    client: str
    TVA = 0.21                  # pas d'annotation → pas un champ
    TVA2: ClassVar[float] = 0.06  # ClassVar → pas un champ

print(Commande.TVA)
```

**À retenir**

- `TVA: float = 0.21` serait un **champ** : il apparaîtrait dans le constructeur et l'affichage.
- `Commande.__annotations__` montre les attributs annotés de la classe.

📚 [Python – `dataclasses` : variables de classe](https://docs.python.org/fr/3/library/dataclasses.html#class-variables)

## `frozen=True` et `replace()`

**Définition** — `@dataclass(frozen=True)` rend les instances **immuables** : toute modification lève une `FrozenInstanceError`. Pour « modifier », on crée une copie avec `replace()`.

**Syntaxe**

```python
from dataclasses import dataclass, FrozenInstanceError, replace

@dataclass(frozen=True)
class Coordonnee:
    lat: float
    lon: float

hornu = Coordonnee(50, 3)
try:
    hornu.lat = 50.5
except FrozenInstanceError as e:
    print(f"Erreur: {e}")

nouveau = replace(hornu, lon=4.2)   # nouvel objet
villes = {hornu: "Hornu"}           # utilisable comme clé
```

**À retenir**

- Une dataclass `frozen` (avec `eq=True`, le défaut) est **hachable** : elle peut servir de clé de dictionnaire ou d'élément de `set`.
- Idéal pour des valeurs qui ne doivent pas changer : coordonnées, adresses, mouvements de stock.

📚 [Python – `dataclasses` : instances figées](https://docs.python.org/fr/3/library/dataclasses.html#frozen-instances)

## `order=True`

**Définition** — `@dataclass(order=True)` génère `<`, `<=`, `>`, `>=`. Les objets se comparent **champ par champ, dans l'ordre de déclaration**, comme des tuples. On peut alors les trier avec `sorted()`, `max()`…

**Syntaxe**

```python
@dataclass(order=True)
class Eleve:
    note: float    # premier champ = premier critère de tri
    nom: str

classe = [Eleve(14, "Bernard"), Eleve(17, "Damien"), Eleve(7, "Pierre")]
sorted(classe, reverse=True)
max(classe)   # Eleve(note=17, nom='Damien')
```

**À retenir**

- L'**ordre des champs** décide du tri : placez le critère principal en premier.
- À note égale, le deuxième champ (`nom`) départage.

📚 [Python – `dataclasses` : `@dataclass`](https://docs.python.org/fr/3/library/dataclasses.html#dataclasses.dataclass)
