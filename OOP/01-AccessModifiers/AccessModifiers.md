# Access Modifiers in Java

> [!NOTE]
> Access modifiers control where a class, field, constructor, or method can be accessed. In Java, a member with no access modifier has **package-private** access; it is not the same thing as the `default` keyword used elsewhere in Java.

## Why Access Modifiers Matter

Access modifiers define boundaries between parts of a program. They help expose a small public API while keeping implementation details and internal state restricted.

For example, a `BankAccount` can make `withdraw()` public but keep `balance` private. Callers can request a withdrawal, while the class remains responsible for enforcing the rule that the balance cannot become negative.

## The Four Access Levels

| Modifier | Same class | Same package | Subclass in another package | Unrelated class in another package |
|---|---:|---:|---:|---:|
| `public` | Yes | Yes | Yes | Yes |
| `protected` | Yes | Yes | Yes, through inheritance | No |
| *(no modifier)* package-private | Yes | Yes | No | No |
| `private` | Yes | No | No | No |

> [!IMPORTANT]
> Java's `protected` access across packages is inheritance-based: a subclass can access the inherited member, subject to Java's receiver-expression rules. It does not make the member public to every class in the subclass's package.

## Visibility Scopes

```mermaid
flowchart TD
    A[Access level] --> B[public]
    A --> C[protected]
    A --> D[package-private]
    A --> E[private]
    B --> F[Everywhere the declaring type is accessible]
    C --> G[Same package and qualifying subclasses]
    D --> H[Same package]
    E --> I[Declaring top-level class or enclosing nest, per Java access rules]
```

### `public`

Accessible from any code that can access the declaring type. Use it for supported APIs intended for callers outside the package.

### `protected`

Accessible within the same package and to subclasses. When a subclass is in another package, access is limited by inheritance rules; it is not general package-wide access.

### Package-private (no modifier)

Accessible only within the same package. This is often useful when several classes in a package cooperate as an implementation detail.

```java
class PackageHelper {
    void normalize() {
        // Accessible to classes in the same package.
    }
}
```

### `private`

Restricts access to the declaring class, with Java's nested-class and nestmate rules applying to closely related nested types. Private fields are commonly used to protect object invariants.

```java
public class BankAccount {
    private long balanceInCents;

    public void deposit(long amountInCents) {
        if (amountInCents <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
        balanceInCents += amountInCents;
    }
}
```

## Top-Level Types and Members

- **Top-level classes and interfaces:** Can be `public` or package-private. They cannot be declared `private` or `protected`.
- **Fields, constructors, and methods:** Can use the applicable access modifiers.
- **Nested types:** Can use access modifiers, including `private` and `protected`, subject to their enclosing type's visibility.
- **Interfaces:** Their members have interface-specific rules; for example, ordinary interface methods are public unless they are private helper methods or have other permitted modifiers.

The effective accessibility of a member also depends on whether its enclosing class and package are accessible.

## Choosing an Access Level

| Goal | Common choice | Reason |
|---|---|---|
| Expose an intended library or application API | `public` | Callers can depend on the supported contract |
| Keep implementation collaboration within a package | Package-private | Avoids making internal types part of the public API |
| Allow controlled extension by subclasses | `protected` | Supports inheritance while limiting general access |
| Protect internal state and helper logic | `private` | Keeps changes and invariants under the class's control |

> [!WARNING]
> Making a member public is a compatibility commitment: other code may start depending on it. Prefer the narrowest access that still supports the intended design.

## Common Confusions

- **Package-private is not a `default` modifier:** It means no access modifier was written.
- **`protected` is not simply "subclasses only":** Same-package code can also access protected members.
- **Private does not mean inaccessible to all related nested code:** Java nestmate rules allow certain nested types to access one another's private members.
- **Visibility is not authorization:** Access modifiers are compile-time language boundaries, not a replacement for runtime user or service authorization.
- **A public member in an inaccessible class is not effectively public:** The declaring type's visibility also matters.

## Key Takeaways

- Java access levels are `public`, `protected`, package-private (no modifier), and `private`.
- Package-private members are visible inside the package, not merely inside one class.
- Cross-package `protected` access follows subclass rules.
- Use the narrowest access level that preserves the intended API and collaboration.
