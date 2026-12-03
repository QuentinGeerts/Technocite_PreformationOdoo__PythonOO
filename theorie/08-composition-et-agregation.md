# Héritage, composition et agrégation

> Démo : [`demo08-composition`](../demonstrations/demo08-composition)

Une classe peut réutiliser une autre classe de deux façons : en **héritant** d'elle (« est un ») ou en **contenant** un objet de cette classe (« a un »). La relation « a un » se décline en composition et agrégation.

## Composition

**Définition** — L'objet principal **crée lui-même** ses composants et les possède. Si l'objet disparaît, ses composants disparaissent avec lui. Il **délègue** une partie de son travail à ces composants.

**Syntaxe**

```python
class Moteur:
    def __init__(self, puissance: int) -> None:
        self.puissance = puissance

    def demarrer(self) -> str:
        return f"Le moteur de {self.puissance}cv démarre."

class Voiture:
    def __init__(self, marque: str, puissance: int) -> None:
        self.marque = marque
        self.moteur = Moteur(puissance)   # créé par la voiture
        self.roues = [Roue(p) for p in ["AVG", "AVD", "ARG", "ARD"]]

    def demarrer(self) -> str:
        return self.moteur.demarrer()     # délégation
```

**À retenir**

- Relation « **a un** » : une voiture *a un* moteur, mais n'*est pas* un moteur (`isinstance(v, Moteur)` → `False`).
- Les composants sont créés **dans** le `__init__` de l'objet principal.
- Exemple de la démo : une `Maison` crée ses `Piece`.

📚 [Python – Classes](https://docs.python.org/fr/3/tutorial/classes.html)

## Agrégation

**Définition** — L'objet principal **reçoit** des objets qui existaient déjà et y fait référence. Ils peuvent être partagés entre plusieurs objets et survivent à leur suppression.

**Syntaxe**

```python
class Professeur:
    def __init__(self, nom: str) -> None:
        self.nom = nom

class Cours:
    def __init__(self, intitule: str, professeur: Professeur) -> None:
        self.intitule = intitule
        self.professeur = professeur   # reçu de l'extérieur

prof = Professeur("Quentin")
cours_python = Cours("Python", prof)
cours_psql = Cours("PostgreSQL", prof)

cours_python.professeur is cours_psql.professeur   # True : même objet
del cours_python                                   # prof existe toujours
```

**À retenir**

- L'objet est passé **en paramètre** du constructeur, pas créé dedans.
- Les objets partagés sont des **références** : modifier `prof.nom` se voit dans tous les cours.
- `del` supprime une variable, pas forcément l'objet : il reste tant qu'une référence existe.

📚 [Python – Classes : un mot sur les noms et les objets](https://docs.python.org/fr/3/tutorial/classes.html#a-word-about-names-and-objects)

## Héritage ou composition ?

**Définition** — L'héritage multiplie les classes quand on combine plusieurs variations (3 canaux × 2 formats = 6 classes). La composition assemble de petits objets interchangeables : on ajoute un format ou un canal sans toucher au reste.

**Syntaxe**

```python
# Héritage : une classe par combinaison
class EmailTexte(Notification): ...
class EmailHtml(Notification): ...
class SmsTexte(Notification): ...
# ... 6 classes

# Composition : on combine un canal et un format
class Notification2:
    def __init__(self, canal, format_) -> None:
        self.canal = canal
        self.format = format_

    def envoyer(self, msg: str) -> str:
        return self.canal.transmettre(self.format.formater(msg))

Notification2(CanalEmail(), FormatHtml()).envoyer("J'ai faim")
```

**À retenir**

- Héritage si la relation est vraiment « **est un** » et stable.
- Composition si la relation est « **a un** » / « utilise un », ou si les variations se combinent.
- La composition s'appuie sur le duck typing : tout objet qui a `formater()` peut servir de format.

**💡 Astuces** — Principe souvent cité : « préférer la composition à l'héritage ». En cas de doute, posez-vous la question « est un » ou « a un ».

📚 [Python – Classes](https://docs.python.org/fr/3/tutorial/classes.html)
