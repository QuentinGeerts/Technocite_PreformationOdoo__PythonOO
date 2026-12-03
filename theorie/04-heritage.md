# Héritage simple et multiple

> Démos : [`demo04-heritage`](../demonstrations/demo04-heritage) · [`demo05-heritage-multiple`](../demonstrations/demo05-heritage-multiple)

L'héritage permet de créer une classe à partir d'une autre : la classe **fille** reçoit les attributs et méthodes de la classe **mère**, puis les complète ou les modifie. Python autorise aussi l'héritage **multiple** (plusieurs classes mères), très utilisé dans Odoo (`_inherit`, mixins).

## Héritage simple

**Définition** — Une classe fille hérite de tout ce que définit sa classe mère : constructeur, attributs, méthodes. On écrit la classe mère entre parenthèses.

**Syntaxe**

```python
class Animal:
    def __init__(self, nom: str, age: int) -> None:
        self.nom = nom
        self.age = age

    def dormir(self) -> str:
        return f"{self.nom} dort. Zzzz"

class Chat(Animal):   # Chat hérite d'Animal
    pass

noirau = Chat("Noirau", 6)   # utilise le __init__ d'Animal
print(noirau.dormir())
```

**À retenir**

- La relation se lit « **est un** » : un chat *est un* animal.
- Un attribut privé du parent (`__nb_heure_sommeil`) est renommé `_Animal__nb_heure_sommeil` : la fille n'y accède pas par son nom simple. Un attribut protégé (`_couleur`) reste utilisable.
- `Chat.__bases__` donne les classes mères ; toute classe hérite au final de `object`.
- `vars(objet)` (ou `objet.__dict__`) liste les attributs d'une instance.

📚 [Python – Classes : héritage](https://docs.python.org/fr/3/tutorial/classes.html#inheritance)

## `super().__init__()`

**Définition** — Quand la fille définit son propre `__init__`, celui du parent n'est **plus appelé automatiquement**. `super().__init__(...)` délègue au parent l'initialisation de ses attributs.

**Syntaxe**

```python
class Chien(Animal):
    def __init__(self, nom: str, age: int, race: str) -> None:
        super().__init__(nom, age)   # le parent initialise nom et age
        self.race = race             # la fille ajoute son attribut
```

**À retenir**

- Oublier `super().__init__()` : l'objet n'a pas les attributs du parent → `AttributeError` dès qu'on lit `chien.nom` (voir `ChienCasse` dans la démo).
- Appelez `super().__init__()` en général **au début** du constructeur, avant d'utiliser les attributs du parent.

📚 [Python – Fonctions natives : `super`](https://docs.python.org/fr/3/library/functions.html#super)

## Redéfinition et extension de méthode

**Définition** — **Redéfinir** une méthode, c'est la réécrire dans la fille pour remplacer complètement le comportement du parent. **Étendre**, c'est la réécrire en appelant la version du parent avec `super()` puis en ajoutant quelque chose.

**Syntaxe**

```python
class Canari(Animal):
    def crier(self) -> str:           # redéfinition
        return "Cui-cui !"

    def se_presenter(self) -> str:    # extension
        texte_parent = super().se_presenter()
        return f"{texte_parent}, je suis un canari"

Animal.se_presenter(c)   # appeler explicitement la version du parent
```

**À retenir**

- La méthode garde le **même nom** et, idéalement, la même signature que celle du parent.
- Python cherche la méthode d'abord dans la classe de l'objet, puis remonte vers les parents.

📚 [Python – Classes : héritage](https://docs.python.org/fr/3/tutorial/classes.html#inheritance)

## `isinstance()` et `issubclass()`

**Définition** — `isinstance(objet, Classe)` vérifie si un objet est une instance de la classe **ou d'une de ses filles**. `issubclass(Fille, Mere)` vérifie la relation entre deux classes.

**Syntaxe**

```python
rex = Chien()
isinstance(rex, Chien)            # True
isinstance(rex, Animal)           # True : un chien est un animal
isinstance(rex, (Chien, Chat))    # True : tuple = « l'un ou l'autre »
issubclass(Chien, Animal)         # True
issubclass(Chien, Chien)          # True : une classe est sa propre sous-classe
Animal.__subclasses__()           # [Chien, Chat]
```

**À retenir**

- `type(rex) is Animal` vaut `False` : `type()` ignore l'héritage. Préférez `isinstance()`.
- Tout objet est une instance de `object`.

📚 [Python – Fonctions natives : `isinstance`](https://docs.python.org/fr/3/library/functions.html#isinstance)

## Héritage multi-niveaux et MRO

**Définition** — Une classe fille peut elle-même avoir des filles : `Voiture` → `VehiculeMotorise` → `Vehicule`. L'ordre dans lequel Python cherche une méthode s'appelle le **MRO** (*Method Resolution Order*).

**Syntaxe**

```python
class Vehicule:
    def decrire(self) -> str:
        return f"Véhicule {self.marque}"

class VehiculeMotorise(Vehicule):
    def decrire(self) -> str:
        return f"{super().decrire()}, {self.puissance} chevaux"

class Voiture(VehiculeMotorise): ...

print(" → ".join(c.__name__ for c in Voiture.__mro__))
# Voiture → VehiculeMotorise → Vehicule → object
```

**À retenir**

- Chaque niveau appelle `super()` : les comportements s'empilent du plus général au plus précis.
- `Classe.__mro__` (ou `Classe.mro()`) affiche l'ordre de recherche.

📚 [Python – L'ordre de résolution des méthodes (MRO)](https://docs.python.org/fr/3/howto/mro.html)

## Héritage multiple

**Définition** — Une classe peut hériter de **plusieurs** classes mères et cumuler leurs capacités.

**Syntaxe**

```python
class Nageur:
    def nager(self) -> str:
        return f"{self.nom} nage."

class Volant:
    def voler(self) -> str:
        return f"{self.nom} vole."

class Canard(Nageur, Volant):
    def __init__(self, nom: str) -> None:
        self.nom = nom

donald = Canard("Donald")
donald.nager(); donald.voler()
isinstance(donald, Volant)   # True
```

**À retenir**

- L'objet est une instance de **chacune** de ses classes mères.
- `hasattr(objet, "voler")` vérifie qu'une méthode existe sans l'appeler.

📚 [Python – Classes : héritage multiple](https://docs.python.org/fr/3/tutorial/classes.html#multiple-inheritance)

## Conflits de noms et problème du diamant

**Définition** — Si deux classes mères définissent la même méthode, Python prend celle de la **première classe trouvée dans le MRO**, donc l'ordre des parents compte. Le **diamant** est le cas où deux parents héritent d'une même classe de base.

**Syntaxe**

```python
class AB(A, B): ...   # AB().decrire() → "A"
class BA(B, A): ...   # BA().decrire() → "B"

class Bas(Gauche, Droite):
    def __init__(self) -> None:
        super().__init__()
# MRO : Bas → Gauche → Droite → Base → object
```

**À retenir**

- La classe elle-même passe toujours en premier dans son MRO.
- `B.decrire(objet)` force l'appel de la version de `B`.
- Avec `super()` partout, chaque classe du diamant est exécutée **une seule fois**.
- Appeler directement `Gauche.__init__(self)` puis `Droite.__init__(self)` exécute `Droite` et `Base` **deux fois** : le `super()` de `Gauche` pointe vers la classe suivante dans le MRO de l'instance (`Droite`), pas vers `Base`.

📚 [Python – L'ordre de résolution des méthodes (MRO)](https://docs.python.org/fr/3/howto/mro.html)

## `super()` coopératif (`**kwargs`)

**Définition** — En héritage multiple, chaque constructeur prend **ses** paramètres et transmet le reste à `super()` avec `**kwargs`. Ainsi, toute la chaîne du MRO est initialisée, quel que soit l'ordre des classes.

**Syntaxe**

```python
class Personne:
    def __init__(self, nom: str, **kwargs) -> None:
        self.nom = nom

class Employe(Personne):
    def __init__(self, salaire: float, **kwargs) -> None:
        super().__init__(**kwargs)
        self.salaire = salaire

class Etudiant(Personne):
    def __init__(self, ecole: str, **kwargs) -> None:
        super().__init__(**kwargs)
        self.ecole = ecole

class Alternant(Employe, Etudiant): ...

loic = Alternant(nom="Loic", salaire=4.59, ecole="Technocite")
```

**À retenir**

- Appelez la classe avec des **arguments nommés** : chaque niveau sait ce qu'il consomme.
- `**kwargs` récupère les arguments restants dans un dictionnaire et `**kwargs` à l'appel les redistribue.
- Les classes restent utilisables seules : `Employe(nom="Quentin", salaire=1)`.

📚 [Python – Fonctions natives : `super`](https://docs.python.org/fr/3/library/functions.html#super)

## Mixins

**Définition** — Un **mixin** est une petite classe qui ajoute un comportement réutilisable (export JSON, affichage…) à d'autres classes, sans être instanciée seule.

**Syntaxe**

```python
import json

class JsonMixin:
    def to_json(self) -> str:
        return json.dumps(vars(self), ensure_ascii=False)

class ReprMixin:
    def __repr__(self) -> str:
        attributs = ', '.join(f"{k}={v!r}" for k, v in vars(self).items())
        return f"{type(self).__name__}({attributs})"

class Product(JsonMixin, ReprMixin):
    def __init__(self, name: str, price: float) -> None:
        self.name = name
        self.price = price
```

**À retenir**

- Un mixin n'a généralement pas de `__init__` et ne dépend que de méthodes génériques (`vars(self)`, `type(self)`).
- Placez les mixins **avant** la classe de base dans la liste des parents, pour que leurs méthodes soient trouvées en premier dans le MRO.
- Nommez-les avec le suffixe `Mixin` pour les reconnaître.

📚 [Python – Classes : héritage multiple](https://docs.python.org/fr/3/tutorial/classes.html#multiple-inheritance)
