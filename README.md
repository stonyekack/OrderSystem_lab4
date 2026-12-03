# Order System – MKSS Exercise 6

This project uses Spring Boot 4.2.0, Spring Web MVC, Spring Data JPA, and H2. It builds on the Clean Architecture from Exercise 4.

## Build and run

Open the root `pom.xml` as a Maven project in IntelliJ, or run these commands from the repository root with Java 21 or later:

```sh
./mvnw clean package
./mvnw spring-boot:run
```

The Maven build includes a Spring application context test. To run the original Exercise 4 tests or start the command-line interface, use the compiled classes:

```sh
java -cp target/classes:target/test-classes com.hsb.mkss1.OrderSystemTests
java -cp target/classes com.hsb.mkss1.OrderSystemMain cli # or gui
```

## Package structure

```text
com.hsb.mkss1
├── entities                       Ring 1: Enterprise Business Rules
│   ├── LineItem                   Replaces Item, Product, Service, and MergeableItem
│   ├── Order
│   └── OrderRepository            Repository interface
│
├── usecases                       Ring 2: Application Business Rules
│   ├── OrderInteractor            Use case interactor, replaces OrderService
│   ├── input
│   │   ├── OrderInputBoundary     Input boundary interface
│   │   ├── AddLineItemInputData
│   │   └── FinishOrderInputData
│   └── output
│       ├── OrderOutputBoundary    Output boundary interface
│       ├── OrderOutputData
│       └── LineItemOutputData
│
├── adapters                       Ring 3: Interface Adapters
│   ├── UserInterface              Combined controller and presenter
│   ├── OrderFormatter             Price formatting, sorting, and summaries
│   ├── console                    CLI controller and presenter, plus input helpers
│   ├── gui                        Swing controller and presenter
│   └── persistence
│       └── InMemoryOrderRepository   Implements entities.OrderRepository
│
├── OrderSystemMain                Wires the CLI or GUI to the use cases
└── OrderSystemApplication         Spring Boot entry point
```

## Changes from Exercise 3 to Exercise 4

| Starting point | Exercise 4 adaptation |
|---|---|
| The repository interface and implementation shared a package. Package placement alone does not violate the Dependency Inversion Principle (DIP). | The interface moved to `entities` and the implementation moved to `adapters.persistence` to reflect the architecture rings. |
| The user interfaces received `Order` entities directly. | `OrderOutputData` records cross the output boundary defined by the use cases. |
| `OrderService` depended on the `ItemFactory` interface, which already followed DIP. | The interactor creates `LineItem` objects directly, as allowed by the exercise. The UI supplies the input data. |
| The GUI requested the order state to refresh its display. | The interactor delivers results and errors through `OrderOutputBoundary`, which the presenter implements. |
| Validation was split between the service and the model. | The entities validate input and enforce order lifecycle rules. The interactor coordinates the operations. |
| The formatter worked with entities. | It works with output data. |

## Dependency rules

`OrderSystemTests` checks these rules:

- `entities` does not import from `usecases`, `adapters`, Swing, or `java.io`.
- `usecases` does not import from `adapters` or Swing and does not use `System.out`.
- `adapters.console` and `adapters.gui` do not import from `entities` or `persistence`.

## Control flow

The CLI or GUI sends input data through `OrderInputBoundary`. `OrderInteractor` uses the `OrderRepository` interface and works with `Order` and `LineItem` entities. It passes `OrderOutputData` to the presenter through `OrderOutputBoundary`.

## Flexibility and overhead

**Flexibility**

- The in-memory repository can be replaced with a database implementation without changing the use cases. A test demonstrates this with a fake repository.
- The CLI and GUI share the same interactor. A third interface, such as a REST API, can be added as another adapter and wired to the same use cases.
- The interactor can be tested using `RecordingPresenter` without starting a UI or a database. The domain rules are testable in plain Java.
- Changes to price formatting, sorting, and display text stay in the adapters.

**Overhead**

- Even a simple operation such as adding an item goes through input data, an input boundary, the interactor, entities, the repository, and an output boundary before reaching the presenter.
- Mapping between entities and input or output data repeats some fields.
- The presenter and interactor reference each other. Wiring them in `OrderSystemMain` adds a step, and callbacks take more effort to trace than direct return values.
- The separation helps when a system grows or changes technology. In this small exercise, the main benefits are learning the architecture and testing the use cases independently.

## Concurrency limits

The map operations and ID assignment support concurrent access. A complete read, change, and update sequence for the same order is not atomic, so two clients could overwrite each other’s changes. The concurrent insert test checks ID assignment only.
