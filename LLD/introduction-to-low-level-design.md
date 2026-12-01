# Introduction to Low-Level Design

> [!NOTE]
> Low-Level Design (LLD) turns the high-level components of a system into concrete classes, interfaces, relationships, data structures, and method flows.

## What is Low-Level Design?

Low-Level Design describes **how a specific feature or module works internally**. It sits between system requirements and implementation:

1. Gather the requirements and identify the actors.
2. Translate the requirements into use cases and edge cases.
3. Define the domain entities and their relationships.
4. Model the entities with classes and interfaces.
5. Specify method flows, state changes, and data structures.
6. Implement and test the design.

For example, a High-Level Design (HLD) may show that an e-commerce system contains a client, API service, payment service, and database. An LLD for "place order" defines the `Order`, `Payment`, and `Cart` objects, the `OrderService.placeOrder()` flow, validation rules, and database operations.

## High-Level Design vs. Low-Level Design

| Dimension | High-Level Design | Low-Level Design |
|---|---|---|
| Primary question | **What components are needed, and how do they interact?** | **How does a component implement a specific responsibility?** |
| Main artifacts | Architecture diagrams, component diagrams, data flow diagrams | Class diagrams, sequence diagrams, interfaces, pseudocode |
| Scope | Complete system or major subsystem | One feature, module, or workflow |
| Typical decisions | Service boundaries, databases, caches, queues, APIs | Object responsibilities, method signatures, relationships, state |
| Common audiences | Architects and engineering teams | Developers implementing and testing the feature |
| Example | "`CheckoutService` calls `PaymentService` and publishes an order event" | "`CheckoutService.placeOrder()` validates the cart, creates an `Order`, reserves inventory, and starts payment" |

> [!IMPORTANT]
> HLD and LLD are complementary. HLD decides **where** responsibilities belong; LLD decides **how** those responsibilities are implemented.

## Building Blocks of LLD

### 1. Requirement Gathering

Start by separating functional requirements from constraints:

- **Functional requirements:** What the system must do.
- **Non-functional requirements:** What quality attributes the solution must meet, such as low latency or high availability.
- **Assumptions:** Statements the design accepts as true until contradicted.
- **Out of scope:** Behavior that should not be implemented in this iteration.
- **Constraints:** Limits such as an existing database, programming language, or API contract.

**Example: parking lot**

- A vehicle enters and receives an available spot.
- The system calculates and charges a parking fee.
- A vehicle exits and the spot becomes available.
- Operators can add or remove parking floors.

Useful follow-up questions include: "Can one vehicle have multiple spots?", "Are peak hours handled differently?", and "What happens if the payment service is unavailable?"

### 2. Use Cases

A use case describes an actor, a goal, and the normal or alternate flow.

| Use case | Actor | Main flow | Important edge case |
|---|---|---|---|
| Park vehicle | Driver | Request spot; assign spot; issue ticket | No compatible spot is available |
| Exit vehicle | Driver | Present ticket; calculate fee; complete exit | Ticket is missing or already used |
| Add floor | Operator | Configure floor and spots | Spot configuration is invalid |

Use cases help reveal business rules before implementation. They also create natural test scenarios.

### 3. UML Diagrams

Unified Modeling Language (UML) diagrams make object relationships and interactions explicit.

- **Class diagram:** Shows classes, attributes, operations, and relationships such as association or inheritance.
- **Sequence diagram:** Shows how objects exchange messages over time.
- **Activity diagram:** Shows decisions and work steps in a process.
- **State diagram:** Shows states and valid transitions for an entity.

The following sequence diagram shows the basic flow for parking a vehicle:

```mermaid
sequenceDiagram
    actor Driver
    participant Service as ParkingService
    participant SpotService
    participant TicketService
    participant Database

    Driver->>Service: parkVehicle(vehicle)
    Service->>SpotService: findAvailableSpot(vehicle.type)
    SpotService->>Database: queryAvailableSpots
    Database-->>SpotService: available spot or empty result

    alt Spot available
        SpotService-->>Service: spot
        Service->>Database: reserveSpot atomically
        Database-->>Service: reservation confirmed
        Service->>TicketService: createTicket(vehicle, spot)
        TicketService->>Database: saveTicket
        Database-->>TicketService: ticketId
        TicketService-->>Service: ticket
        Service-->>Driver: parking ticket
    else No compatible spot
        SpotService-->>Service: no spot
        Service-->>Driver: parking unavailable
    end
```

### 4. Domain Modeling

A domain model identifies the concepts that carry meaning in the problem and the responsibilities assigned to each concept.

For a parking lot, possible entities include:

| Entity | Important responsibility | Example state |
|---|---|---|
| `ParkingLot` | Coordinate floor and spot lookup | Name, floors |
| `ParkingFloor` | Manage its own spots | Floor number, spot list |
| `ParkingSpot` | Reserve and release a physical location | Spot type, occupied status |
| `Vehicle` | Describe the vehicle requiring a spot | License plate, vehicle type |
| `ParkingTicket` | Connect a vehicle to a spot and entry time | Ticket ID, timestamps |
| `FeeCalculator` | Calculate the parking charge | Pricing strategy |

Start with responsibilities, not with a large inheritance hierarchy. For example, a `ParkingSpot` should know whether it is free or occupied, but a `ParkingLot` is a better owner for coordinating an entry request across floors.

### 5. Implementing the Design

The implementation should follow the responsibilities established in the design:

1. Keep domain objects and mutable state protected by clear methods.
2. Depend on interfaces when implementations may change.
3. Make invalid state transitions difficult or impossible.
4. Return explicit errors or result objects for predictable failure handling.
5. Write unit tests for normal, boundary, and failure cases.

#### Example skeletal design

```text
ParkingService
├── findAvailableSpot(vehicleType)
├── reserveSpot(spotId)
└── createTicket(vehicle, spot)

ParkingSpot
├── type
├── state
├── reserve(vehicle)
└── release()

ParkingTicket
├── ticketId
├── vehicle
├── spot
└── entryTime
```

This is not a complete implementation. It establishes the module boundaries and the first data flow.

## Trade-offs in LLD

| Choice | Advantage | Cost or risk |
|---|---|---|
| Simple concrete classes | Easy to understand and implement | Harder to replace implementations |
| Interface-based design | Supports multiple implementations and focused testing | Adds extra types and indirection |
| Overly detailed inheritance hierarchy | Reuses code | May create incorrect coupling and rigid models |
| Composition | Flexible behavior through smaller components | Requires clear object ownership |
| Rich domain objects | Enforce invariants near the data | Can complicate persistence and serialization |
| Anemic data classes | Simple to serialize and map | Business rules become scattered across services |

> [!NOTE]
> Use abstractions only where a real variation or a clear test boundary exists. "We might need it later" often adds complexity without present value.

## Concurrency and Failure Modes

Even a small module should account for events that occur out of order or fail halfway through.

### Common failure modes

- **Race on the last parking spot:** Two requests can both read the same spot as available.
- **Partial update:** The spot is reserved, but ticket creation fails.
- **Duplicate request:** A retry creates more than one ticket or charge.
- **Invalid state transition:** An occupied spot is reserved again or a completed ticket is used twice.
- **Database failure:** A reservation or write cannot be confirmed.

### Basic defensive mechanisms

- Perform availability checks and spot reservation as one atomic database operation.
- Use a unique request or ticket ID for idempotent retries.
- Use an explicit spot state machine.
- Return failure to the caller instead of silently retrying without a limit.
- Roll back or compensate for partial multi-step operations.

> [!WARNING]
> A local object check such as `if (!spot.isOccupied())` is not a safe concurrency lock by itself. Database updates must remain atomic across concurrent requests.

## Putting the Process Together

```mermaid
flowchart LR
    A[Requirements] --> B[Use cases]
    B --> C[Domain entities]
    C --> D[UML diagrams]
    D --> E[Class contracts]
    E --> F[Implementation]
    F --> G[Unit and integration tests]
    G -->|New edge case| B
```

For a beginner interview or project, the LLD output can be a small set of artifacts:

1. Requirement and assumption list.
2. Main use cases and edge cases.
3. Class or component diagram.
4. Sequence diagram for the critical flow.
5. Public method contracts.
6. Test cases for success and failure paths.

## Key Takeaways

- **LLD focuses on implementation:** modules, classes, functions, interfaces, relationships, and data structures.
- **HLD defines the system shape:** components, dependencies, storage, and communication.
- **Requirements drive the model:** unclear assumptions become incorrect behaviors.
- **Use cases expose edge cases:** they are especially important for state changes and failures.
- **UML communicates structure and flow:** class diagrams show structure; sequence diagrams show interaction.
- **Good LLD is testable:** each responsibility should have clear inputs, outputs, and error behavior.

## Suggested Practice

Before writing code, design one small module and answer these questions:

- What are the system and feature inputs?
- What actors or external services interact with it?
- Which objects own each responsibility?
- What data must be stored, and what can be derived?
- What happens when a dependency fails or a concurrent request arrives?
- Which cases must be covered by tests?
