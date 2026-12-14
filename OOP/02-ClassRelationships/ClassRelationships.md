# Class Relationships in UML

UML class diagrams show both the structure of classes and how they relate. Understanding the relationship type helps clarify ownership, lifecycle, and coupling in a design.

> [!NOTE]
> The relationship labels describe common modeling intent. A diagram should communicate the actual domain rules; do not choose a relationship only because its symbol looks familiar.

## Relationship Types at a Glance

| Relationship | Meaning | UML notation |
|---|---|---|
| Inheritance (generalization) | One type specializes another: an **is-a** relationship | Solid line with a hollow triangle pointing to the base type |
| Association | Objects are connected or know about one another | Solid line |
| Aggregation | A whole refers to parts that can exist independently | Solid line with a hollow diamond at the whole |
| Composition | A whole strongly owns parts whose lifecycle is tied to it | Solid line with a filled diamond at the whole |
| Dependency | One element temporarily uses another | Dashed arrow pointing to the supplier |

```mermaid
classDiagram
    direction LR
    Vehicle <|-- Car : inheritance
    Teacher "1" --> "0..*" Course : association
    Team "1" o-- "0..*" Player : aggregation
    House "1" *-- "1..*" Room : composition
    ReportService ..> Report : dependency
```

## 1. Inheritance (Generalization)

Inheritance models a specialized type that can be used where its more general base type is expected.

- **Example:** `Car` is a `Vehicle`.
- **Notation:** A solid line with a hollow triangle pointing toward the base class.
- **Design check:** Can every `Car` honor the contract expected of a `Vehicle`?

Inheritance is a type relationship. It should not be used only to reuse a few fields or methods; composition is often a better fit for shared capabilities.

## 2. Association

Association means objects are connected or one object knows about another. The relationship can be one-way or navigable in both directions. Multiplicity labels describe how many instances can participate.

- **Example:** A `Teacher` teaches courses; a course may have one or more teachers, depending on the domain rules.
- **Notation:** A solid line; optional arrows may show navigability.
- **Multiplicity examples:** `1`, `0..1`, `*`, `0..*`, `1..*`.

Association alone does not specify who owns the other object's lifecycle.

## 3. Aggregation

Aggregation is a weak whole-part relationship. The whole refers to parts, but those parts can exist independently or be shared.

- **Example:** A `Team` groups `Player` objects; a player can remain a player if a team is disbanded.
- **Notation:** A solid line with a hollow diamond on the whole side.
- **Lifecycle:** The whole does not necessarily create or destroy its parts.

> [!NOTE]
> UML's shared-aggregation semantics are intentionally broad and used inconsistently in practice. Add a clear description when the hollow diamond does not communicate a concrete domain rule.

## 4. Composition

Composition is a strong whole-part relationship. The composite owns its parts, and the parts' lifecycle is generally controlled by that whole.

- **Example:** A `House` is composed of `Room` objects in a model where rooms have no independent lifecycle outside that house.
- **Notation:** A solid line with a filled diamond on the whole side.
- **Lifecycle:** Deleting or replacing the whole usually removes or replaces its owned parts in the model.

Composition describes ownership semantics, not necessarily a particular programming-language memory-management feature.

## 5. Dependency

Dependency indicates that one element temporarily uses another, for example as a method parameter, local variable, or short-lived collaborator.

- **Example:** `ReportService` uses `Report` while generating output.
- **Notation:** A dashed arrow from the dependent client to the supplier.
- **Coupling:** A change to the supplier may affect the dependent client if the used contract changes.

An association usually represents a more persistent structural connection; a dependency often represents temporary use.

## Compare the Relationships

| Question | Inheritance | Association | Aggregation | Composition | Dependency |
|---|---|---|---|---|---|
| Core idea | Type specialization | Structural connection | Weak whole-part | Strong whole-part ownership | Temporary use |
| "Is-a" or "has/uses-a"? | Is-a | Knows/connected-to | Has-a | Owns-a | Uses-a |
| Lifecycle ownership implied? | No | No | Usually no | Yes, in the model | No |
| Common UML line | Solid + hollow triangle | Solid line | Solid + hollow diamond | Solid + filled diamond | Dashed arrow |

## Choosing the Right Relationship

Ask these questions while modeling:

1. **Can one type substitute for another?** Consider inheritance only if the subtype preserves the base contract.
2. **Does one object maintain a lasting reference to another?** Model an association.
3. **Can the part exist independently or be shared?** If so, aggregation may express the intent, though a plain association may be clearer.
4. **Does the whole control the part's lifecycle?** Composition may fit.
5. **Is the other type used only during an operation?** A dependency may fit.

> [!WARNING]
> Composition should not be inferred simply because one class stores a reference to another. Establish the lifecycle and ownership rules first.

## Common Modeling Mistakes

- **Using inheritance for code reuse alone:** It creates a type contract and coupling, not just shared implementation.
- **Treating aggregation and composition as synonyms:** Their lifecycle ownership implications differ.
- **Drawing every reference as composition:** A field reference does not prove strong ownership.
- **Omitting multiplicity:** Readers cannot tell whether a relationship is one-to-one, optional, or one-to-many.
- **Overusing dependency arrows:** A diagram should show important relationships, not every local variable.
- **Ignoring navigability:** If only one side knows about the other, show or explain that direction when it matters.

## Key Takeaways

- Inheritance models specialization; association models a connection; dependency models temporary use.
- Aggregation and composition are both whole-part relationships, with different ownership implications.
- UML symbols are useful only when they reflect real domain rules.
- Include multiplicity and ownership details when they affect implementation.
