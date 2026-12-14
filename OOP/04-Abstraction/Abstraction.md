# Abstraction

> [!NOTE]
> **Abstraction** exposes the essential operations and guarantees a caller needs, while hiding implementation details that the caller does not need to manage.

## Why Abstraction Matters

A checkout service should be able to request a payment without knowing the provider's API, credentials, or network protocol. A stable abstraction lets the checkout flow focus on its responsibility while a payment implementation handles provider-specific details.

```mermaid
classDiagram
    class PaymentMethod {
        <<interface>>
        +pay(amount)
    }
    class CardPayment {
        -providerToken
        +pay(amount)
    }
    class WalletPayment {
        -walletId
        +pay(amount)
    }
    class CheckoutService {
        +checkout(paymentMethod, amount)
    }
    PaymentMethod <|.. CardPayment
    PaymentMethod <|.. WalletPayment
    CheckoutService --> PaymentMethod : depends on
```

The abstraction is `PaymentMethod`. It describes the capability needed by checkout; it does not prescribe how each provider processes payment.

## Example

```text
interface PaymentMethod
    pay(amount)

class CheckoutService
    checkout(paymentMethod, amount)
        paymentMethod.pay(amount)
```

The contract should explain important behavior, such as what a successful result means and how a declined or unavailable payment is reported. Hiding implementation details must not hide guarantees callers need.

## Common Forms

Terminology varies across languages and learning materials. Common forms include:

- **Data abstraction:** Expose meaningful operations on a value or object while hiding how its data is represented or stored.
- **Procedural or control abstraction:** Provide a higher-level operation that hides lower-level steps, such as `checkout()` or `save()`.
- **Interface or abstract-type abstraction:** Define a contract that multiple implementations can satisfy.

## Advantages and Trade-offs

| Advantages | Trade-offs |
|---|---|
| **Simplifies callers:** Users depend on a small contract instead of internal details. | **Can obscure behavior:** Vague contracts may hide errors, guarantees, or limitations. |
| **Allows implementation changes:** A provider can change without rewriting every caller. | **Adds indirection:** Too many abstraction layers make simple flows harder to trace. |
| **Supports substitution and testing:** Implementations or test doubles can be used through the same contract. | **May be premature:** An abstraction without a real boundary or variation can add needless complexity. |
| **Enables parallel work:** Teams can work against an agreed contract. | **Requires contract discipline:** Changes to the contract affect all implementations and callers. |

> [!IMPORTANT]
> A useful abstraction hides complexity without hiding important guarantees. State meaningful outcomes, errors, and limits in the contract.

## Good Practices

- Name abstractions after the capability or role they represent.
- Keep contracts focused on what callers actually need.
- Make failure behavior and important guarantees explicit.
- Add an abstraction when it creates a real boundary, variation point, or test seam.
- Avoid exposing provider-specific details in a contract meant to be provider-independent.

## Common Mistakes

- **Confusing abstraction with encapsulation:** Abstraction defines what callers can rely on; encapsulation controls access to internal state.
- **Creating interfaces for every class:** An interface is useful when it clarifies a boundary, not merely because a class exists.
- **Making contracts too broad:** Implementations should not be forced to support unrelated or meaningless operations.
- **Hiding failure modes:** A clean API should still make important errors observable to its callers.

## Key Takeaways

- Abstraction reduces the knowledge a caller needs.
- A contract communicates supported operations and their guarantees.
- Interfaces, abstract types, and higher-level operations are common ways to express abstraction.
- Keep abstractions purposeful, focused, and honest about failures.
