# Encapsulation

> [!NOTE]
> **Encapsulation** keeps an object's data and the operations that manage it together, while controlling how other code can access or change its internal state.

## Why Encapsulation Matters

Suppose any part of a program can directly change a bank account's balance. A caller could accidentally set it to a negative amount or bypass withdrawal rules. Encapsulation gives the account control over its own state so it can validate every change.

```mermaid
classDiagram
    class BankAccount {
        -Money balance
        +deposit(amount)
        +withdraw(amount)
        +getBalance()
    }
    class Caller
    Caller --> BankAccount : uses public operations
```

The caller requests an operation; the account decides whether the operation is valid and updates its private state.

## Example

```text
class BankAccount
    private balance

    deposit(amount)
        require amount > 0
        balance = balance + amount

    withdraw(amount)
        require amount > 0
        require amount <= balance
        balance = balance - amount
```

The account maintains the invariant `balance >= 0`. Rather than letting callers assign the balance directly, it exposes operations with clear rules.

## Common Access Levels

Visibility terminology varies by language. Common forms include:

- **Public:** Available through the type's external API.
- **Private:** Available only within the declaring type, subject to language-specific rules.
- **Protected:** Available to the declaring type and some derived types.
- **Package, module, or internal:** Available within a language-defined scope.

Access modifiers are tools for enforcing boundaries, but encapsulation also depends on the public API being thoughtfully designed.

## Advantages and Trade-offs

| Advantages | Trade-offs |
|---|---|
| **Protects invariants:** Prevents callers from bypassing validation rules. | **Requires an API:** Callers need methods or properties to perform allowed changes. |
| **Reduces coupling:** Internal representation can change without changing callers. | **Can add boilerplate:** Wrappers that enforce no real rule add little value. |
| **Improves clarity:** The type communicates which operations are supported. | **Can hide too much:** An awkward or incomplete API makes legitimate use difficult. |
| **Localizes debugging:** State changes happen through a smaller set of operations. | **Does not guarantee thread safety:** Concurrent access still needs an appropriate strategy. |

> [!WARNING]
> Private fields prevent direct access, but do not automatically make an object thread-safe. Shared mutable state may require synchronization or database transactions.

## Good Practices

- Keep state private when external code should not change it arbitrarily.
- Expose operations that express valid actions, such as `withdraw(amount)`, rather than a general-purpose setter.
- Validate inputs at the boundary where state changes.
- Avoid returning mutable internal collections that callers can modify without validation.
- Keep each class responsible for invariants it can actually enforce.

## Common Mistakes

- **Adding getters and setters for every field:** This may expose the representation without protecting any rules.
- **Treating private data as the whole concept:** A type also needs cohesive behavior and a clear API.
- **Assuming encapsulation solves distributed consistency:** A local object cannot by itself enforce a rule across multiple application instances.
- **Making every member inaccessible:** Excessive hiding can make a type hard to use and test.

## Key Takeaways

- Encapsulation controls how state is accessed and changed.
- Put validation close to the state and behavior it protects.
- A well-designed API exposes valid operations without leaking unnecessary implementation details.
- Encapsulation helps preserve local invariants, but concurrency and persistence need their own guarantees.
