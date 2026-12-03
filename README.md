# Order System – MKSS Exercise 6

This project uses Spring Boot 4.2.0, Spring Web MVC, Spring Data JPA, and H2. It builds on the Clean Architecture from Exercise 4.

## Build and run

In IntelliJ, import the root `pom.xml` and select the `OrderSystemApplication` run configuration. From the terminal, use Java 21 or later and run these commands from the repository root:

```sh
./mvnw clean package
./mvnw spring-boot:run
```

The Maven build runs the Spring application context test. To run the standalone order system tests or start the CLI or Swing UI, use the compiled classes:

```sh
java -cp target/classes:target/test-classes com.hsb.mkss1.OrderSystemTests
java -cp target/classes com.hsb.mkss1.OrderSystemMain cli # or gui
```

## Architecture

The project has two entry points. `OrderSystemApplication` starts Spring Boot with Spring Web MVC, JPA, and H2. `OrderSystemMain` starts the CLI or Swing GUI and connects it to the order use cases. The CLI and GUI currently store orders in `InMemoryOrderRepository`. Connecting those use cases to a REST controller and JPA storage is the next part of Exercise 6.

```text
src/main/java/com/hsb/mkss1/
├── entities/               Order, LineItem, and the OrderRepository interface
├── usecases/
│   ├── OrderInteractor     Creates, updates, and finishes orders
│   ├── input/              Input boundary and request records
│   └── output/             Output boundary and result records
├── adapters/
│   ├── console/            CLI and console input helpers
│   ├── gui/                Swing UI
│   ├── persistence/        InMemoryOrderRepository
│   ├── OrderFormatter      Order display formatting
│   └── UserInterface       Shared interface for the CLI and GUI
├── OrderSystemApplication  Spring Boot entry point
└── OrderSystemMain         CLI and GUI entry point
```

The CLI and GUI call the use cases through `OrderInputBoundary`. `OrderInteractor` works with the domain entities and the `OrderRepository` interface, then sends the result to the UI through `OrderOutputBoundary`.
