# Polymorphism

> [!NOTE]
> **Polymorphism** lets code use a common operation or type with different implementations, so the behavior can vary according to the concrete type or values involved.

## Why Polymorphism Matters

A notification workflow should not need a separate branch for every delivery method. If email and SMS notifications share a `send` contract, the workflow can call that operation and let the selected implementation handle its own delivery behavior.

```mermaid
sequenceDiagram
    participant Caller
    participant Notify as NotificationService
    participant Contract as Notification
    participant Impl as Selected implementation

    Caller->>Notify: notify(notification, message)
    Notify->>Contract: send(message)
    Contract->>Impl: dispatch to concrete behavior
    Impl-->>Notify: result
    Notify-->>Caller: notification outcome
```

The service depends on the contract rather than checking whether the implementation is email, SMS, or another supported type.

## Runtime Example: Overriding

```text
interface Notification
    send(message)

class EmailNotification implements Notification
    send(message)
        send email message

class SmsNotification implements Notification
    send(message)
        send text message

function notifyUser(notification, message)
    notification.send(message)
```

`notifyUser` accepts the common contract. At runtime, the concrete implementation determines which `send` behavior runs.

## Common Forms

- **Subtype or runtime polymorphism:** A base-type or interface reference can refer to different implementations. An overridden method is selected at runtime in languages that support this model.
- **Ad hoc polymorphism:** The same operation name works with different parameter types or implementations. Examples include method/function overloading and operator overloading where supported.
- **Parametric polymorphism:** Generic or template code works with a family of types while preserving type constraints, such as a `List<T>`.

Some courses group these ideas into **compile-time/static** versus **runtime/dynamic** polymorphism. Overloading is commonly described as compile-time polymorphism and overriding as runtime polymorphism, but exact rules vary by language. Generics and templates are often treated as a separate form.

## Advantages and Trade-offs

| Advantages | Trade-offs |
|---|---|
| **Reduces type checks:** Callers can use a contract instead of branching on each concrete type. | **Can hide the implementation path:** It may take more effort to find which behavior runs. |
| **Supports extension:** New implementations can often be added without rewriting contract-based callers. | **Requires a good contract:** A broad or unclear contract may not fit every implementation. |
| **Improves testability:** A test double can stand in for a dependency. | **Adds indirection:** Dynamic dispatch or generic code can be harder for beginners to trace. |
| **Separates responsibilities:** Callers coordinate work while implementations own their specific behavior. | **Can be overused:** A single stable behavior may not need several interchangeable types. |

> [!IMPORTANT]
> Polymorphism is most useful when behavior genuinely varies but callers should remain independent of that variation.

## Good Practices

- Define a small contract around the operation callers need.
- Keep each implementation responsible for its own behavior and failure mapping.
- Make important outcomes observable through return values or explicit errors.
- Prefer polymorphic behavior over repeated concrete-type checks when the variation belongs behind a stable contract.
- Use generics when behavior is structurally the same across types and type safety is important.

## Common Mistakes

- **Using a contract that is too broad:** Implementations may be forced to provide unsupported operations.
- **Hiding errors behind a common method:** Callers still need enough information to handle declines, timeouts, or failures.
- **Creating many implementations without meaningful variation:** Extra types can make the design harder to follow.
- **Confusing overriding and overloading:** Overriding replaces inherited behavior; overloading provides multiple signatures with a shared name where the language allows it.
- **Assuming all languages dispatch identically:** Resolution rules for overloads, generics, virtual methods, and interfaces vary.

## Key Takeaways

- Polymorphism lets different implementations be used through a common operation or type.
- Runtime overriding, ad hoc overloading, and parametric generics/templates are common forms.
- It can reduce branching and support extension, but adds indirection and depends on a clear contract.
- Choose the form of polymorphism that fits the variation and the language.
