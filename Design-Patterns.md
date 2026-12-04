# Design Patterns

## Why do we need design patterns?

We need design patterns to create systems that are **maintainable**, **extendable** and **reliable**.

---

## Design Patterns

### 1. Repository Pattern

**PROBLEM:** you have a service and a controller and both need to get data from the database, so you simply add the query there. The problem starts when you start adding validation, business rules, calculations, and API responses. Eventually one class knows too much about the database and too much about the business logic.

Repository handles this issue by keeping the queries in one place, inside the repository. When the service or controller asks for (`findById(101)`, `save(order)`), they only send the request to the repository and don't know anything about how the data is stored in the database.

- Helps with testing and adding a mock instead of the real database.
- When the database is changed later, most of the application will remain the same, because only the query for the database changes, but the rest of the application still uses this repository.

**Mostly known in:** Spring Boot, .NET, and NestJS

```mermaid
flowchart LR
    C["Controller"] --> R
    S["Service"] --> R
    R["Repository<br/>findById / save"]
    R -->|"production"| DB[("Real Database")]
    R -.->|"tests"| M[("Mock / In-memory")]
```

---

### 2. Factory Pattern

**PROBLEM:** when you have multiple implementations of the same functionality, and you don't want every part of your code to know how they are being implemented.

**e.g.:** if you are building a payment system with Stripe and later you add MyFatoorah, without a factory the code will change for every new payment gateway that you add later.

Basically, your application will say *"I need a payment provider"*, and the factory decides, based on the configuration and the business rule, which payment provider to return (Stripe, PayPal, or MyFatoorah).

> [!NOTE]
> Factory is about *creating* the right object, while Strategy (below) is about *choosing the behaviour* at runtime.

So now the rest of the application's implementation is preserved independently, and later adding any new payment gateway would be easy.

> "keeping object creation in one place without letting the other code worry about these implementations"

```mermaid
flowchart LR
    A["Application<br/>I need a payment provider"] --> F{"Payment Factory"}
    CFG["Configuration +<br/>Business Rules"] -.-> F
    F -->|"creates"| S["Stripe"]
    F -->|"creates"| P["PayPal"]
    F -->|"creates"| MF["MyFatoorah"]
```

---

### 3. Singleton Pattern

**PROBLEM:** there are some places where creating multiple instances of the same object doesn't make sense. **THINK ABOUT:** configuration manager, logging service, caching manager, shared resource — they should have one consistent instance throughout the whole application.

Singleton pattern ensures that one instance of a particular object exists during the application life-cycle.

This prevents unnecessary object creation, and makes sure different parts of the application (e.g. payment services, order services, customer services) use the same shared resource.

```mermaid
flowchart LR
    P["Payment Service"] --> L
    O["Order Service"] --> L
    C["Customer Service"] --> L
    L(["Logger<br/>ONE shared instance"])
```

> [!CAUTION]
> Be aware that this pattern, if treated like a global variable, may end up with hidden dependencies around the application services and introduce difficulties in the testing process.

---

### 4. Strategy Pattern

**PROBLEM:** modern backends may need to perform the same operation in different ways based on the situation (e.g. you are building an e-commerce store, where premium customer discounts differ from the student discount, and the festival promotion has totally different discounts). One way to solve this is to make an IF-CONDITION and handle it in one function, adding more conditions based on every new rule.

**INSTEAD:** we might have an `interface DiscountStrategy` so that we can create one strategy per condition, and the application can select the right strategy at runtime based on the situation. So if the application introduces a new strategy, we can add it without changing the other strategies.

**Can be used in:**

1. authentication
2. payment
3. shipping
4. tax rules
5. recommendations

and many more areas.

```mermaid
classDiagram
    class Checkout {
        +applyDiscount(order)
    }
    class DiscountStrategy {
        <<interface>>
        +calculate(order)
    }
    class PremiumDiscount
    class StudentDiscount
    class FestivalDiscount
    Checkout --> DiscountStrategy : picks one at runtime
    DiscountStrategy <|.. PremiumDiscount
    DiscountStrategy <|.. StudentDiscount
    DiscountStrategy <|.. FestivalDiscount
```

---

### 5. Observer Pattern

**PROBLEM:** think about a customer that is placing an order, which might require:

1. inventory to be updated
2. confirmation email to be sent
3. loyalty points to be credited
4. analytics to be recorded
5. notifications to be sent

So the order service would have all these functionalities inside, and this introduces complexity; also if everything runs in one synchronous flow and one part fails, all the others fail. This introduces what is known as being tightly coupled to the other system services.

Observer pattern gives us a different way to handle that. For example, the order service may publish an event called *order placed*, and the services that are interested in the event will start to react to that event independently. It would never be a concern of the order service to know who is going to react and how it is going to react. So that will leave the system loosely coupled, and adding a new behaviour later will be easy and independent from the others.

```mermaid
flowchart LR
    O["Order Service"] -->|"publishes"| E{{"OrderPlaced event"}}
    E --> I["Inventory"]
    E --> M["Confirmation Email"]
    E --> L["Loyalty Points"]
    E --> A["Analytics"]
    E --> N["Notifications"]
```

**Commonly used to implement this idea across services:** Kafka, RabbitMQ, Azure Service Bus, AWS SNS, and Google Pub/Sub.

---

### 6. Builder Pattern

**PROBLEM:** when the application grows we might have an object with many optional properties (e.g. user profile — one profile has only email and name, while another has name, email, phone, address, picture, company, social links, subscriptions, and notifications). Passing such a thing to a constructor, you might end up with 10-15 parameters per constructor, which will make the code hard to read and easy to misuse.

Builder pattern will allow you to construct the object step by step instead of providing every parameter at once. You configure the object and build it when it is ready. This will allow the parameters to be identified explicitly and avoid the parameters being passed in the wrong order.

**Commonly used** when working with a complex configuration object, and the same approach is being used in (Java, Kotlin, .NET, and multiple cloud SDKs).

> "BASICALLY when creating an object is too complicated, we create it one-step-at-a-time" instead of putting everything in one huge constructor.

```mermaid
flowchart LR
    B["new UserBuilder()"] --> S1[".name()"]
    S1 --> S2[".email()"]
    S2 --> S3[".phone()"]
    S3 --> S4[".address()"]
    S4 --> BU[".build()"]
    BU --> U(["User object<br/>ready"])
```

---

### 7. Adapter Pattern

**PROBLEM:** backends rarely work in isolation, so you might be integrating with (e.g. payment gateway, banking system, shipping provider, third-party API, even old legacy code), and one of the biggest problems in integrations is that each one has its own way of representing data like (`customer_id`, `customerID`, `Id` etc.), and maybe one returns JSON and the other returns XML. So if every one of these spreads inside your application, every part of the system needs to understand how each one is formatted and works, which makes the code complex and difficult to maintain.

Adapter pattern works by creating a layer that sits between your application and the external applications. It understands the external system's format and translates it into your system's format.

So your system can work with one interface, and the adapter works as a translator to the other systems' formats.

So if one external system changes its format later, you will only change the adapter responsible for it instead of the whole application.

> "adapter is a translator that lets two systems talk to each other without changing their representation"

```mermaid
flowchart LR
    APP["Your Application<br/>one interface"] --> AD1["Payment Adapter"]
    APP --> AD2["Bank Adapter"]
    APP --> AD3["Legacy Adapter"]
    AD1 -->|"JSON: customer_id"| X1["Payment Gateway"]
    AD2 -->|"JSON: customerID"| X2["Banking System"]
    AD3 -->|"XML: Id"| X3["Legacy System"]
```

---

### 8. Decorator Pattern

**PROBLEM:** you start with a `ProductService` that returns only product information. Later the team needs to add (caching, logging, performance monitoring, authorization, auditing, rate limiting, etc.). If every new requirement is going to change the code in that service, that service will be responsible for too many things and become difficult to understand. Decorator allows you to add these different behaviours without changing the original implementation.

So a decorator allows you to wrap the `ProductService` with caching, and then logging, and then metrics, and then authorization — like every circle wraps the other one — allowing these decorators to be combined without being changed.

This is similar to the idea behind middlewares in backend implementations.

> "the important idea is to extend behaviour by wrapping existing functionalities rather than constantly changing the core implementation in our system"

```mermaid
flowchart LR
    R(["Request"]) --> A["Authorization"]
    A --> M["Metrics"]
    M --> L["Logging"]
    L --> C["Caching"]
    C --> P["ProductService<br/>core, unchanged"]
    P -.->|"response travels back<br/>through every layer"| R
```

---

### 9. CQRS Pattern

**Stands for:**

| Letter | Word |
| :----: | ---- |
| **C** | Command |
| **Q** | Query |
| **R** | Responsibility |
| **S** | Segregation |

Basically, instead of using the same approach for reading and writing, it is the idea of separating the reading and writing of the same data by responsibilities.

**e.g.:** let's say we are building a social media app where millions of users read others' profiles more than they write (post) every day. As the system grows, the responsibilities of writing and reading are going to be different, so using the same module and infrastructure for both sides may not always be the right option.

So we might separate it like this:

1. **Commands** => responsible for updating the data
2. **Queries** => responsible for retrieving the data

This will allow each side to be optimized independently.

```mermaid
flowchart LR
    CL(["Client"]) -->|"write"| CMD["Command side<br/>create / update"]
    CL -->|"read"| QRY["Query side<br/>fetch"]
    CMD --> WDB[("Write Database")]
    WDB -->|"sync / events"| RDB[("Read Database<br/>optimized for reads")]
    QRY --> RDB
```

Keep in mind that the read side may be briefly out of date after a write, because the data is synced from the write database (this is known as eventual consistency).

So later, writing and reading may use different models, infrastructure, and databases. This can be very useful for high-traffic applications, where read-heavy and write-heavy workloads may have different characteristics.

> [!NOTE]
> Keep in mind it is not something that you build for every application, as it may introduce complexity that you don't need, so start small and extend based on the problem you face.

---

### 10. Circuit Breaker Pattern

**PROBLEM:** distributed applications rely on other services that come from a third party, and sooner or later they might break (e.g. your application relies on a third-party payment gateway, and that payment gateway goes down. Without any protection, your application will continue sending requests and waiting for timeouts, and connections and threads may get too occupied. As more requests pile up behind the stuck ones, the application may start running into problems even though the original failure was in another service). **AND HERE EXACTLY** is when the circuit breaker pattern becomes useful.

On repeated failure the circuit opens (open means requests are blocked; closed means normal flow) and temporarily stops sending requests to the unhealthy service, instead of waiting for a timeout every time. So the system may respond with a fallback response, or handle the failure in a different way. After a while the circuit moves to a *half-open* state and allows a small number of requests to go through to test whether the service is back. If it works again, the circuit closes and goes back to normal.

**TECHNOLOGIES:** Resilience4j, Polly and Istio

It is beneficial for cloud-native and distributed systems.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : repeated failures
    Open --> HalfOpen : after a wait time
    HalfOpen --> Closed : test requests succeed
    HalfOpen --> Open : test requests fail

    Closed : Requests flow normally
    Open : Requests blocked, fallback response
    HalfOpen : A few test requests allowed
```

---

## Conclusion

Real backends don't only choose one of these patterns; they usually work together because each one solves a real problem in the system. So you don't need to memorize the definition behind each one — you need to understand the problem and what the suitable pattern for it is, and recognize when it will make your code easier to maintain, easier to extend, or more resilient.
