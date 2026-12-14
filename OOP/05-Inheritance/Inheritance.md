# Inheritance

> [!NOTE]
> **Inheritance** defines a more specialized type from a more general type. It is appropriate when an instance of the specialized type can safely be used anywhere the general type is expected.

## Why Inheritance Matters

Inheritance can represent a genuine subtype relationship and share behavior common to related types. For example, an `EmailNotification` and an `SmsNotification` may both fulfill a `Notification` contract, while implementing delivery differently.

```mermaid
classDiagram
    class Notification {
        <<abstract>>
        +send(message)
    }
    class EmailNotification {
        +send(message)
    }
    class SmsNotification {
        +send(message)
    }
    Notification <|-- EmailNotification
    Notification <|-- SmsNotification
```

The arrow indicates that the specific notification types derive from the general type. In a real design, this relationship is valid only if both derived types honor the expectations of `Notification`.

## Example

```text
class Notification
    send(message)

class EmailNotification extends Notification
    send(message)
        send email message

class SmsNotification extends Notification
    send(message)
        send text message
```

Code that accepts a `Notification` can work with either subtype if both preserve the base type's contract.

## Common Structural Types

| Form | Shape | Description |
|---|---|---|
| Single | `A -> B` | One derived class extends one base class. |
| Multilevel | `A -> B -> C` | A derived class is itself extended by another class. |
| Hierarchical | `A -> B` and `A -> C` | Several derived classes share a base class. |
| Multiple | `A + B -> C` | One type inherits from more than one base type. |
| Hybrid | Combination of forms | A design combines multiple inheritance structures. |

Language support differs. Some languages allow multiple class inheritance; others restrict it but support multiple interfaces, traits, or mixins.

## Advantages and Trade-offs

| Advantages | Trade-offs |
|---|---|
| **Shares common behavior:** Related types can reuse suitable implementation. | **Couples types:** Changes to a base class may affect all derived classes. |
| **Expresses specialization:** A hierarchy can make a genuine subtype relationship clear. | **Can become fragile:** Deep or broad hierarchies are difficult to understand and modify. |
| **Supports substitutability:** Code can work with a base type and accept derived types. | **Can violate expectations:** A subtype that cannot honor the base contract surprises callers. |
| **Can enable runtime polymorphism:** Overridden behavior can vary by concrete type. | **Language constraints differ:** Multiple inheritance can introduce ambiguity and complexity. |

> [!WARNING]
> Do not use inheritance only to reuse a few lines of code. The derived type must be a valid substitute for the base type, not just share some implementation.

## Inheritance or Composition?

| Prefer inheritance when... | Prefer composition when... |
|---|---|
| The derived type truly satisfies the base type's contract. | A type needs to use or delegate work to another component. |
| The specialization is stable and meaningful. | Behavior should be swappable or combined at runtime. |
| Shared behavior naturally belongs to the base type. | Inheritance would create a deep or fragile hierarchy. |

Composition builds behavior by giving an object references to collaborators. For example, a `CheckoutService` can contain a `PaymentMethod` dependency rather than inherit from a payment provider.

## Good Practices

- Use inheritance for a real **is-a** relationship, not merely a code-sharing shortcut.
- Keep hierarchies shallow and base-class responsibilities focused.
- Ensure derived classes preserve the base type's documented behavior.
- Prefer composition for **has-a** or **uses-a** relationships.
- Check language-specific rules for multiple inheritance, method resolution, and constructors.

## Common Mistakes

- **Modeling a role as a permanent subtype:** A user's role may change over time and may be better represented as data or a composed capability.
- **Overriding behavior in surprising ways:** Callers should not need subtype-specific exceptions to use a base type safely.
- **Building deep hierarchies too early:** Future reuse is not guaranteed, but hierarchy coupling is immediate.
- **Confusing interface implementation with class inheritance:** Both can define relationships, but an interface typically specifies a contract without sharing instance state.

## Key Takeaways

- Inheritance models specialization and can reuse behavior.
- A derived type should honor the base type's contract.
- Single, multilevel, hierarchical, multiple, and hybrid inheritance describe common hierarchy shapes; language support varies.
- Composition is often more flexible when a type merely uses another component.
