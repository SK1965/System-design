# Generics and Wildcards in Java

> [!NOTE]
> **Generics** let types and methods work with values of different types while preserving compile-time type checks. Java **wildcards** (`?`) express flexibility when consuming or producing values through a generic type.

## Why Generics?

Without generics, a collection may accept unrelated values and require callers to cast retrieved objects. A type error can then appear at runtime.

```java
List<String> names = new ArrayList<>();
names.add("Mina");
String name = names.get(0);
```

The compiler checks that the list contains strings, so the caller does not need a cast.

## Generic Classes and Methods

### Generic class

```java
class Box<T> {
    private final T value;

    Box(T value) {
        this.value = value;
    }

    T get() {
        return value;
    }
}

Box<String> greeting = new Box<>("Hello");
String text = greeting.get();
```

`T` is a type parameter. At a use site, `String` is the type argument.

### Generic method

```java
static <T> T first(List<T> values) {
    return values.get(0);
}
```

A generic method declares its own type parameter before the return type. The compiler can often infer the type argument from the call.

## Type Parameters and Bounds

Type parameters can use meaningful names such as `T` (type), `E` (element), `K` (key), and `V` (value). These are conventions, not special keywords.

A bound restricts which types can be used:

```java
static <T extends Number> double sumAsDouble(List<T> values) {
    double sum = 0;
    for (T value : values) {
        sum += value.doubleValue();
    }
    return sum;
}
```

In Java, `extends` in a type-parameter bound can refer to a class or interface. Multiple bounds are possible, with a class bound (if present) listed first.

## Java Wildcards

Java generic types are invariant: `List<Integer>` is **not** a subtype of `List<Number>`, even though `Integer` is a subtype of `Number`. Wildcards allow APIs to express controlled flexibility.

| Wildcard | Meaning | Typical use |
|---|---|---|
| `<?>` | A list or other generic value of some unknown type | Read values as `Object`; accept a generic value without depending on its element type |
| `<? extends T>` | Some unknown subtype of `T` | Read `T` values from a producer |
| `<? super T>` | Some unknown supertype of `T` | Write `T` values to a consumer |

### Unbounded wildcard: `<?>`

Use an unbounded wildcard when the code does not need to know the element type:

```java
static void printAll(List<?> values) {
    for (Object value : values) {
        System.out.println(value);
    }
}
```

The method can accept `List<String>`, `List<Integer>`, and other lists. It cannot safely add a non-null element because the actual element type is unknown.

### Upper-bounded wildcard: `<? extends T>`

Use an upper bound when a method needs to **read/produce** values as type `T` or a subtype:

```java
static double total(List<? extends Number> values) {
    double sum = 0;
    for (Number value : values) {
        sum += value.doubleValue();
    }
    return sum;
}
```

This accepts `List<Integer>` or `List<Double>`. Reading as `Number` is safe. Adding an `Integer` is not safe because the actual list might be a `List<Double>`.

### Lower-bounded wildcard: `<? super T>`

Use a lower bound when a method needs to **write/consume** values of type `T`:

```java
static void addDefaults(List<? super Integer> destination) {
    destination.add(0);
    destination.add(1);
}
```

This accepts a list whose element type is `Integer` or a supertype such as `Number` or `Object`. Values read from it have only the guaranteed type `Object`.

## PECS: Producer Extends, Consumer Super

A useful Java guideline is **PECS**:

- **Producer Extends:** If a parameter produces values for your code to read as `T`, consider `? extends T`.
- **Consumer Super:** If a parameter consumes values of type `T` from your code, consider `? super T`.
- **Neither or both:** Use an exact type such as `List<T>` when the API both reads and writes `T`, or when exact type matching is important.

```java
static <T> void copy(List<? extends T> source, List<? super T> destination) {
    for (T value : source) {
        destination.add(value);
    }
}
```

The source produces `T` values; the destination consumes them.

> [!IMPORTANT]
> Bounds affect what can safely be read or written through a reference. They do not change the actual type of the underlying collection.

## Generics vs. Wildcards

| Use | Example | Best when |
|---|---|---|
| Type parameter | `<T> T first(List<T> values)` | The same type must be related across multiple positions in the API or in its return type |
| Wildcard | `void print(List<?> values)` | The API accepts a generic value but does not need to name its type |
| Bounded wildcard | `void sum(List<? extends Number> values)` | The API needs variance for a producer or consumer |

If a method needs to express a relationship between two arguments, a named type parameter is often clearer than separate wildcards.

## Restrictions and Trade-offs

- **Compile-time safety:** Generics catch many type mistakes before the program runs.
- **Reusable APIs:** A class or method can work with many types without losing type information at compile time.
- **More complex signatures:** Nested bounds and wildcards can be difficult to read.
- **Type erasure:** Java generally erases generic type arguments at runtime; for example, `List<String>` and `List<Integer>` do not provide distinct runtime `List` classes.
- **Primitive types:** Java generic type arguments must be reference types; use wrapper types such as `Integer` rather than `int`.
- **Generic arrays:** Creating arrays of parameterized types is restricted because arrays and generics have different runtime type behavior.
- **Static context:** A class's type parameter cannot be used as the type of a static field because the type parameter belongs to instances of the generic class.

> [!WARNING]
> Do not use raw types such as `List` when a parameterized type is available. Raw types bypass generic checks and can reintroduce runtime `ClassCastException`s.

## Common Mistakes

- **Assuming generic types are covariant:** `List<Integer>` is not assignable to `List<Number>`.
- **Adding to `? extends T`:** The actual element type may be a more specific subtype.
- **Reading a specific `T` from `? super T`:** The value may be any supertype; only `Object` is guaranteed.
- **Using a wildcard when a named type parameter is needed:** Use `<T>` when the API must connect argument and return types.
- **Overcomplicating bounds:** Start with the narrowest signature that correctly expresses the use case.
- **Expecting generic type arguments at runtime:** Type erasure limits many runtime checks and operations.

## Key Takeaways

- Generics provide reusable code with compile-time type checking.
- `<?>` means the element type is unknown; `<? extends T>` is useful for producers; `<? super T>` is useful for consumers.
- Remember **PECS**: Producer Extends, Consumer Super.
- Java generic types are invariant, and generic type arguments are generally erased at runtime.
- Use named type parameters when types must be related; use wildcards when flexibility is needed at an API boundary.
