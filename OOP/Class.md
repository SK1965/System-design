# Classes and Objects

> [!NOTE]
> A **class** defines a type: the data an object holds and the operations it supports. An **object** is a particular instance of that class, with its own identity and state.

## What Is a Class?

A class groups related state and behavior behind a clear boundary. For example, a `BankAccount` can hold an account identifier and balance, and provide operations such as `deposit` and `withdraw`.

The class is the definition; each account is a separate object created from that definition:

```text
BankAccount class
├── accountId
├── balance
├── deposit(amount)
└── withdraw(amount)

Objects created from it:
├── accountA: accountId = "A-101", balance = 500
└── accountB: accountId = "B-204", balance = 120
```

Changing `accountA` should not change `accountB`. They share the class definition, but each object normally has its own instance state.

## Class Structure

A class commonly contains:

- **Fields or attributes:** Data that describes an object, such as a balance or status.
- **Methods or operations:** Actions the object can perform, such as depositing money.
- **Constructor:** Initialization logic used when creating an object.
- **Access control:** Rules that determine which code can read or change members.
- **Invariants:** Conditions that must remain true for every valid object.

```mermaid
classDiagram
    class BankAccount {
        -String accountId
        -Money balance
        +deposit(amount)
        +withdraw(amount)
        +getBalance()
    }
```

The `-` and `+` markers are common UML notation for private and public members. Exact access-control syntax depends on the programming language.

## Why Use Classes?

- **Encapsulation:** Keep state and the rules for changing it together. A balance should not be set to an arbitrary value by unrelated code.
- **Clear responsibilities:** An object offers operations related to its purpose rather than exposing every internal detail.
- **Reusable types:** Create many objects that follow the same rules without copying their behavior.
- **Maintainability:** Internal implementation can change while the public operations remain stable.
- **Testability:** Test the object's behavior through its supported operations and verify its invariants.

> [!IMPORTANT]
> A class is useful when it clarifies ownership of state or behavior. Do not create a class for every noun; unnecessary classes can add indirection without improving the design.

## State, Behavior, and Invariants

Consider a simple account model:

```text
class BankAccount
    private balance

    constructor(openingBalance)
        require openingBalance >= 0
        balance = openingBalance

    deposit(amount)
        require amount > 0
        balance = balance + amount

    withdraw(amount)
        require amount > 0
        require amount <= balance
        balance = balance - amount
```

Its invariant is `balance >= 0`. Keeping the field private and exposing validated methods helps preserve that rule.

- **State:** The current values held by an object.
- **Behavior:** The operations that can read or change that state.
- **Invariant:** A condition that must be true before and after each public operation.

If a rule must hold across multiple objects or concurrent requests, an in-memory class alone may not be enough. For example, preventing two transactions from spending the same persisted balance may also require a database transaction or concurrency control.

## Class vs. Object

| Concept | Meaning | Example |
|---|---|---|
| Class | Reusable definition of state and behavior | `BankAccount` |
| Object | A particular instance of a class | The account belonging to customer A |
| Instance field | State stored separately on each object | One account's `balance` |
| Static or class member | State or behavior associated with the class itself, if the language supports it | A shared account-count metric |

> [!WARNING]
> Shared mutable static or class-level state can couple otherwise independent objects. Use it deliberately, especially in concurrent applications.

## When Should You Use a Class?

Use a class when one or more of these apply:

- **State has rules:** Values must be validated or kept consistent.
- **Behavior belongs with that state:** The type can provide operations that preserve its invariants.
- **Multiple instances are needed:** Each instance has its own identity or lifecycle.
- **A domain concept has meaningful behavior:** For example, `Order`, `ParkingSpot`, or `Payment`.
- **An implementation boundary helps:** A small class can hide a replaceable implementation behind a stable interface.

A plain function or data structure may be simpler when the operation is stateless and has no meaningful ownership or lifecycle. Choose the simplest construct that makes the responsibility clear.

## Common Design Trade-offs

| Approach | Benefits | Costs and risks |
|---|---|---|
| Public fields | Simple to read and construct | Callers can bypass validation and break invariants |
| Encapsulated fields and methods | Protects rules and allows implementation changes | Adds methods and requires thoughtful API design |
| One large class | Fewer files and direct access to data | Accumulates unrelated responsibilities and becomes difficult to test |
| Many tiny classes | Responsibilities can be isolated | Excessive indirection and coordination overhead |
| Inheritance | Shares a contract or behavior for a genuine subtype relationship | Tight coupling; changes in a base class affect subclasses |
| Composition | Builds behavior from collaborating objects | Requires explicit collaboration and ownership |

## Common Mistakes

- **Putting everything in one class:** Split responsibilities when parts change for different reasons.
- **Using inheritance only to reuse code:** Prefer composition unless the subtype truly satisfies the parent type's contract.
- **Exposing mutable internals:** Returning a modifiable collection can let callers bypass class rules.
- **Mixing class and instance state:** Shared data can cause surprising cross-object behavior.
- **Creating an anemic model by default:** Data-only objects may be appropriate, but place business rules somewhere explicit and cohesive.
- **Assuming objects are automatically thread-safe:** Concurrent access to shared mutable state needs a deliberate synchronization or transactional strategy.

## Key Takeaways

- A **class** defines a type; an **object** is one instance of that type.
- A well-designed class groups related state and behavior and protects its invariants.
- Use classes to clarify responsibility, not just to mirror every noun in a requirement.
- Prefer small, cohesive types and use composition when it models the relationship better than inheritance.
- Consider persistence and concurrency separately; an in-memory object cannot by itself enforce system-wide guarantees.
