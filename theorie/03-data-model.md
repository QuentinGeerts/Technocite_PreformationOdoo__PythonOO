# Data model (méthodes spéciales)

> Démo : [`demo03-data-model`](../demonstrations/demo03-data-model)

Les méthodes spéciales (ou *dunder methods*, pour *double underscore*) sont appelées par Python lui-même : `print()` appelle `__str__`, `==` appelle `__eq__`, `+` appelle `__add__`, `len()` appelle `__len__`… En les définissant, nos objets se comportent comme des types natifs.

## `__init__`, `__str__` et `__repr__`

**Définition** — `__init__` initialise l'objet. `__str__` renvoie une représentation **lisible pour l'utilisateur** (utilisée par `print` et `str`). `__repr__` renvoie une représentation **précise pour le développeur** (utilisée par `repr`, la console et l'affichage des listes).

**Syntaxe**

```python
class Produit:
    def __init__(self, nom: str, prix: float) -> None:
        self.nom = nom
        self.prix = prix

    def __str__(self) -> str:
        return f"{self.nom} à {self.prix} €"

    def __repr__(self) -> str:
        return f"Produit(nom={self.nom}, prix={self.prix})"

p = Produit("Carte graphique", 534.99)
print(p)          # Carte graphique à 534.99 €
print(repr(p))    # Produit(nom=Carte graphique, prix=534.99)
print(f"{p!r}")   # idem, dans une f-string
```

**À retenir**

- Sans `__init__`, Python fournit un constructeur vide ; dès qu'on en écrit un, il remplace celui par défaut (`SansRien()` sans argument devient une erreur).
- Sans `__str__`, `print` utilise `__repr__` ; sans les deux, il affiche l'adresse mémoire.
- Idéalement, `__repr__` ressemble au code qui recrée l'objet.

📚 [Python – Modèle de données : `__repr__`](https://docs.python.org/fr/3/reference/datamodel.html#object.__repr__)

## `__format__`

**Définition** — `__format__` est appelée par les f-strings quand on ajoute un format après `:` (`f"{p:ticket}"`). On peut ainsi inventer ses propres formats d'affichage.

**Syntaxe**

```python
def __format__(self, format_spec: str) -> str:
    if format_spec == "court":
        return self.nom
    if format_spec == "ticket":
        return f"{self.nom:.<20}{self.prix:>8.2f} €"
    return self.nom

print(f"{p:ticket}")   # Carte graphique.....  534.99 €
```

**À retenir**

- `format_spec` contient le texte placé après les `:` dans la f-string.
- Prévoyez toujours un format par défaut (dernier `return`).

📚 [Python – Modèle de données : `__format__`](https://docs.python.org/fr/3/reference/datamodel.html#object.__format__)

## Comparaisons et `__hash__`

**Définition** — Par défaut, `==` compare l'**identité** des objets (même adresse mémoire). `__eq__` permet de comparer leur **contenu**. `__lt__`, `__le__` (et leurs symétriques) gèrent `<`, `<=`, `>`, `>=`. `__hash__` rend l'objet utilisable dans un `set` ou comme clé de `dict`.

**Syntaxe**

```python
class Rating:
    def __init__(self, value: int) -> None:
        self.value = value

    def __eq__(self, value: object) -> bool:
        if not isinstance(value, Rating):
            return False
        return self.value == value.value

    def __lt__(self, value: object) -> bool:
        if not isinstance(value, Rating):
            return False
        return self.value < value.value

    def __hash__(self) -> int:
        return hash(self.value)

print(Rating(4) == Rating(4))   # True
print({Rating(4), Rating(4), Rating(1)})   # 2 éléments
```

**À retenir**

- `!=` utilise automatiquement `__eq__` : inutile d'écrire `__ne__`.
- Python déduit `>` de `__lt__` et `>=` de `__le__` (en inversant les opérandes).
- Si vous définissez `__eq__`, définissez aussi `__hash__`, sinon l'objet ne peut plus aller dans un `set`.
- Deux objets égaux doivent avoir le même hash : basez `__hash__` sur les mêmes attributs que `__eq__`.

**💡 Astuces** — Pour un type inconnu, la documentation recommande de retourner `NotImplemented` plutôt que `False` : Python essaie alors la comparaison dans l'autre sens.

📚 [Python – Modèle de données : comparaisons riches](https://docs.python.org/fr/3/reference/datamodel.html#object.__lt__)

## Opérateurs (`__add__`)

**Définition** — Les opérateurs arithmétiques appellent des méthodes spéciales : `a + b` appelle `a.__add__(b)`. On peut ainsi « additionner » des objets métier, par exemple un panier et un article.

**Syntaxe**

```python
class Panier:
    def __add__(self, other: object) -> "Panier":
        if isinstance(other, Article):
            self.__ajouter_article(other)
        if isinstance(other, Panier):
            for article, quantite in other.articles.items():
                self.__ajouter_article(article, quantite)
        return self

p1 = Panier()
p1 = p1 + a1 + a2 + a2
p2 += a3   # sans __iadd__, Python utilise __add__
```

**À retenir**

- `__add__` doit **retourner** un résultat, sinon `p1 + a1` vaut `None`.
- Ici `__add__` modifie le panier de gauche (`self`) : `p1 + p2` change donc `p1`. Pour un `+` sans effet de bord, créez et retournez un **nouveau** panier.
- Autres opérateurs : `__sub__` (`-`), `__mul__` (`*`), `__iadd__` (`+=`)…

📚 [Python – Modèle de données : émuler les types numériques](https://docs.python.org/fr/3/reference/datamodel.html#object.__add__)

## Conteneurs (`__getitem__`, `__len__`, `__iter__`…)

**Définition** — Un objet devient un **conteneur** en implémentant les méthodes utilisées par les collections : accès par crochets, taille, appartenance, parcours, valeur de vérité.

**Syntaxe**

```python
class Panier:
    def __setitem__(self, article, quantite): ...   # panier[article] = 3
    def __getitem__(self, article): ...             # panier[article]
    def __len__(self): ...                          # len(panier)
    def __contains__(self, article): ...            # article in panier
    def __iter__(self):                             # for article in panier
        return iter(self.__articles)
    def __bool__(self):                             # if panier:
        return bool(self.__articles)
```

**À retenir**

- `__len__` doit retourner un entier ≥ 0.
- `__iter__` retourne un **itérateur** ; le plus simple est de déléguer à une collection interne (`iter(self.__articles)`).
- Sans `__bool__`, Python utilise `__len__` : un conteneur vide est « faux ».
- Les clés d'un `dict` doivent être hachables : `Article` définit `__eq__` **et** `__hash__`.

📚 [Python – Modèle de données : émuler les types conteneurs](https://docs.python.org/fr/3/reference/datamodel.html#emulating-container-types)

## Objets appelables (`__call__`)

**Définition** — `__call__` permet d'appeler un objet comme une fonction : `doubler(4)`. L'objet garde un état (ici le facteur) entre les appels.

**Syntaxe**

```python
class Multiplicateur:
    def __init__(self, facteur: float) -> None:
        self.facteur = facteur

    def __call__(self, value: float) -> float:
        return value * self.facteur

doubler = Multiplicateur(2)
print(doubler(4))                    # 8
print(list(map(doubler, [2, 3, 4]))) # [4, 6, 8]
print(callable(doubler))             # True
```

**À retenir**

- Un objet appelable peut être passé partout où l'on attend une fonction (`map`, `sorted(key=…)`…).
- `callable(x)` indique si `x` peut être appelé.

📚 [Python – Modèle de données : `__call__`](https://docs.python.org/fr/3/reference/datamodel.html#object.__call__)

## Gestionnaire de contexte (`__enter__` / `__exit__`)

**Définition** — Un gestionnaire de contexte s'utilise avec `with`. `__enter__` est appelée à l'entrée du bloc (ouvrir une ressource), `__exit__` à la sortie (la libérer), **même si une erreur survient**.

**Syntaxe**

```python
class FileReader:
    def __init__(self, path: str, mode="r") -> None:
        self.path = path
        self.mode = mode

    def __enter__(self):
        self.file = open(self.path, self.mode, encoding="UTF-8")
        return self.file          # valeur reçue par "as"

    def __exit__(self, exc_type, exc, tb):
        self.file.close()

with FileReader("data.txt") as file:
    for line in file.readlines():
        print(line)
```

**À retenir**

- Ce que retourne `__enter__` est la variable après `as`.
- `__exit__` reçoit le type, la valeur et la trace de l'exception éventuelle (`None` si tout s'est bien passé).
- C'est le même mécanisme que `with open(...) as f:` : la fermeture est garantie.

📚 [Python – Modèle de données : gestionnaires de contexte](https://docs.python.org/fr/3/reference/datamodel.html#with-statement-context-managers)
