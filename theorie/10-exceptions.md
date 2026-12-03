# Exceptions

> Démo : [`demo10-exceptions`](../demonstrations/demo10-exceptions)

Une exception est un objet levé quand quelque chose se passe mal. Si personne ne l'attrape, le programme s'arrête et affiche un *traceback*. On apprend ici à les attraper, à les lever et à créer ses propres exceptions métier.

## `try` / `except`

**Définition** — Le code risqué se place dans `try`. Si une exception survient, Python saute dans le premier `except` dont le type correspond.

**Syntaxe**

```python
try:
    int("a")
except ValueError as e:
    print(f"Type: {type(e).__name__} | message: {e}")

try:
    note = float(saisies[index])
    resultat = 20 / note
except IndexError:
    print("Pas de saisie")
except ValueError:
    print("Pas un nombre")
except ZeroDivisionError:
    print("La note ne peut pas être 0")

except (ValueError, TypeError) as e:   # un except pour plusieurs types
    ...
```

**À retenir**

- `as e` donne accès à l'objet exception (son message : `str(e)`).
- Les `except` sont testés **dans l'ordre** : le premier qui correspond gagne.
- Attrapez des exceptions **précises** ; un `except` sans type cache les vraies erreurs.

📚 [Python – Erreurs et exceptions : gestion des exceptions](https://docs.python.org/fr/3/tutorial/errors.html#handling-exceptions)

## `else` et `finally`

**Définition** — `else` s'exécute seulement si **aucune** exception n'a été levée dans le `try`. `finally` s'exécute **dans tous les cas** : succès, erreur ou même `return`.

**Syntaxe**

```python
def diviser(a: float, b: float) -> float:
    try:
        resultat = a / b
    except ZeroDivisionError:
        print("division par 0 impossible")
    else:
        return resultat
    finally:
        print("Fin du calcul")   # toujours affiché
    return 0.0
```

**À retenir**

- Mettez dans `try` uniquement le code qui peut échouer, la suite dans `else`.
- `finally` sert à libérer les ressources (fermer un fichier, une connexion).

📚 [Python – Erreurs et exceptions : actions de nettoyage](https://docs.python.org/fr/3/tutorial/errors.html#defining-clean-up-actions)

## Hiérarchie des exceptions

**Définition** — Les exceptions sont des classes organisées en arbre : `ZeroDivisionError` hérite de `ArithmeticError`, `IndexError` et `KeyError` héritent de `LookupError`, et presque toutes héritent de `Exception`. Un `except` attrape le type indiqué **et toutes ses sous-classes**.

**Syntaxe**

```python
try:
    {'a': 0}['b']
except LookupError as e:          # attrape KeyError et IndexError
    print(type(e).__name__)       # KeyError
```

**À retenir**

- Placez les `except` du **plus précis au plus général** : `except Exception` en premier attraperait tout et les suivants ne serviraient jamais.
- `issubclass(ZeroDivisionError, ArithmeticError)` vérifie une relation de la hiérarchie.

📚 [Python – Exceptions natives : hiérarchie des exceptions](https://docs.python.org/fr/3/library/exceptions.html#exception-hierarchy)

## Lever une exception (`raise`)

**Définition** — `raise` déclenche volontairement une exception, par exemple quand une méthode reçoit une valeur invalide. C'est **l'appelant** qui décide comment réagir.

**Syntaxe**

```python
def regler(self, valeur: float) -> None:
    if not isinstance(valeur, (int, float)):
        raise TypeError(f"Nombre attendu (reçu: {type(valeur).__name__})")
    if not self.MIN <= valeur <= self.MAX:
        raise ValueError(f"{valeur} °C est hors limites")
    self.__temperature = float(valeur)

# Relancer la même exception après un traitement
try:
    thermostat.regler(valeur)
except ValueError:
    print("[LOG] Réglage refusé")
    raise
```

**À retenir**

- `TypeError` = mauvais type ; `ValueError` = bon type mais valeur incorrecte.
- `raise` seul, dans un `except`, relance l'exception en cours avec son traceback intact.
- Une exception non attrapée **remonte la pile des appels** jusqu'au premier `try/except` (ou jusqu'au crash).

📚 [Python – Erreurs et exceptions : déclencher des exceptions](https://docs.python.org/fr/3/tutorial/errors.html#raising-exceptions)

## Exceptions personnalisées

**Définition** — Une exception personnalisée est une classe qui hérite de `Exception`. On crée en général une classe de base pour tout le domaine, puis des sous-classes précises qui portent des attributs utiles.

**Syntaxe**

```python
class BibliothequeError(Exception):
    """Classe mère de toutes les erreurs de la bibliothèque"""

class LivreIntrouvableError(BibliothequeError):
    def __init__(self, isbn: str) -> None:
        self.isbn = isbn
        super().__init__(f"Aucun livre avec l'ISBN {isbn}")

try:
    livre = biblio.emprunter(isbn, membre)
except LivreIndisponibleError as e:
    print(e.titre, e.emprunteur)       # attributs de l'exception
except BibliothequeError as e:         # toutes les autres erreurs métier
    print(f"Erreur: {e}")
else:
    print(livre.titre)
```

**À retenir**

- Nommez-les avec le suffixe `Error`.
- La classe de base (`BibliothequeError`) permet d'attraper toutes les erreurs du domaine en un seul `except`.
- `super().__init__(message)` définit le message affiché par `str(e)`.
- Une exception est une classe comme une autre : elle peut avoir des attributs et des propriétés calculées (`QuotaDepasseError.actuel`).

📚 [Python – Erreurs et exceptions : exceptions définies par l'utilisateur](https://docs.python.org/fr/3/tutorial/errors.html#user-defined-exceptions)
