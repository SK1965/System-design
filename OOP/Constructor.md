# Constructors

> [!NOTE]
> A **constructor** is initialization logic associated with creating an object. Its job is to establish a valid starting state before the object is used.

## Why Constructors Matter

An object should not become available in a half-initialized or invalid state. A constructor can require essential inputs, validate them, and assign the initial fields.

For example, a `ParkingTicket` may require a ticket ID, vehicle, parking spot, and entry time. Creating it without one of those values could leave later operations unable to calculate a fee or identify the parked vehicle.

## Basic Creation Flow

The exact mechanics vary by language, but object creation commonly follows this conceptual sequence:

```mermaid
sequenceDiagram
    participant Caller
    participant Runtime
    participant Constructor
    participant Object

    Caller->>Runtime: create ParkingTicket(id, vehicle, spot)
    Runtime->>Object: allocate instance
    Runtime->>Constructor: initialize instance with arguments
    Constructor->>Object: validate inputs and set initial state
    Constructor-->>Runtime: initialization succeeds
    Runtime-->>Caller: initialized ticket
```

In many object-oriented languages, allocation and initialization are distinct steps handled together by the language's creation syntax. Some languages expose or customize them differently.

## Common Constructor Forms

Constructor terminology and support differ between languages. These are common patterns, not universal language rules.

| Form | Purpose | Example use |
|---|---|---|
| Default constructor | A constructor supplied by the language or compiler when the class declares none | Create an object with language-defined default field values |
| No-argument constructor | An explicitly declared constructor that takes no arguments | Create an object whose defaults are meaningful and valid |
| Parameterized constructor | Requires values needed to establish valid initial state | Create an account with an ID and opening balance |
| Copy constructor or equivalent | Creates an object from another object of the same type | Copy a configuration or value object |
| Overloaded constructor | Provides multiple creation signatures in languages that support constructor overloading | Create a user with either required details or details plus preferences |
| Named constructor or factory | Makes the creation intention explicit, often when overloads are unavailable or ambiguous | `fromConfig(...)`, `emptyCart()`, or `forGuest(...)` |
| Private constructor | Restricts direct creation, usually when another controlled creation method is provided | Enforce singleton-like or validated factory creation |

### Default vs. No-Argument Constructor

These terms are often confused:

- **Default constructor:** Commonly means one automatically provided by the compiler or language when no constructor is declared. Its behavior is language-specific.
- **No-argument constructor:** A constructor that takes no parameters. It may be written explicitly, or generated in some languages.

Declaring another constructor may prevent automatic generation of a default constructor in some languages. Check the rules of the language in use instead of assuming one will still exist.

## Example: Required and Optional Inputs

Language-neutral pseudocode:

```text
class ParkingTicket
    private ticketId
    private vehicle
    private spot
    private entryTime

    constructor(ticketId, vehicle, spot, entryTime)
        require ticketId is not empty
        require vehicle is present
        require spot is present
        require entryTime is present

        this.ticketId = ticketId
        this.vehicle = vehicle
        this.spot = spot
        this.entryTime = entryTime
```

This constructor makes the essential dependencies explicit and prevents creating a ticket that lacks the data required by its later behavior.

If optional configuration is growing, prefer a clearly named factory or configuration object over a constructor with many positional parameters. For example, `ParkingTicket.create(...)` can make validation or creation intent explicit.

## Constructor Chaining

Some languages allow one constructor to delegate to another. This can reduce duplicated initialization:

```text
constructor(name)
    delegate to constructor(name, defaultPreferences)

constructor(name, preferences)
    validate(name)
    set name
    set preferences
```

Use chaining to keep one authoritative initialization path. Be aware that languages impose specific rules about when a parent constructor or another constructor must be called.

> [!IMPORTANT]
> Avoid duplicating initialization logic across constructor variants. If the rules drift, two objects of the same class may start in inconsistent states.

## Constructor Design Principles

- **Require essential values:** Make mandatory dependencies visible in the creation API.
- **Validate at the boundary:** Reject invalid inputs before storing them as object state.
- **Establish invariants:** The object should be usable immediately after successful construction.
- **Keep work predictable:** Constructors should initialize state, not perform slow or remote operations.
- **Keep parameters manageable:** Group related optional settings or use a named factory if a signature becomes hard to understand.
- **Control side effects:** Avoid charging payments, sending messages, or writing to remote systems during construction. These actions can fail and are difficult to retry safely.

> [!WARNING]
> A constructor that opens network connections or performs database writes can fail halfway through creation, block callers, and create resources that are hard to clean up. Prefer explicit lifecycle methods or a factory/service that can report and manage those failures.

## Common Failure Modes

- **Invalid initial state:** Missing validation permits impossible values to enter the system.
- **Ambiguous overloads:** Call sites are difficult to read or resolve when parameter lists are similar.
- **Too many parameters:** Callers pass values in the wrong order or use meaningless placeholders.
- **Duplicated initialization:** Constructor variants gradually apply different rules.
- **Leaking `this` before initialization completes:** Another object or thread can observe partially initialized state.
- **Hidden side effects:** Constructing an object unexpectedly consumes resources or changes external state.
- **Shallow copying mutable data:** A copied object may unintentionally share mutable collections or nested objects with its source.

## Constructors vs. Factory Methods

| Consideration | Constructor | Factory method |
|---|---|---|
| Call-site intent | Directly creates an instance | Can communicate a named creation scenario |
| Return type | Usually creates an instance of the declaring type | Can return an interface, subtype, cached instance, or error/result type, depending on language |
| Validation | Can validate initial state | Can validate and choose among creation paths |
| Complexity | Best for straightforward initialization | Useful when creation has choices or needs orchestration |
| Side effects | Should generally remain limited | Can coordinate dependencies, but remote effects still need explicit failure handling |

Prefer a constructor for simple object initialization. Use a factory when the name or controlled creation logic adds meaningful clarity; do not add one solely as an extra layer.

## Language Differences

Constructor syntax and guarantees are not identical across object-oriented languages:

- **Java and C#:** Commonly use constructors with the class name and may support overloaded constructors.
- **Python:** Uses `__init__` to initialize an instance; object allocation is handled separately by `__new__`.
- **C++:** Supports constructors, member initialization lists, copy and move constructors, and destructor/lifetime rules.
- **JavaScript:** Class constructors use the `constructor` keyword; there is one constructor method per class, so named static factories are often used for alternate creation paths.

These are broad examples. Consult the specific language's rules for default generation, inheritance, initialization order, copying, and cleanup.

## Key Takeaways

- Constructors define the conditions for creating a valid object.
- The default constructor and an explicitly written no-argument constructor are not always the same.
- Use required parameters and validation to protect the initial state.
- Keep constructors fast and predictable; move remote work and multi-step workflows into explicit services or factories.
- Constructor features and guarantees vary by language, so treat names and examples as patterns rather than universal rules.
