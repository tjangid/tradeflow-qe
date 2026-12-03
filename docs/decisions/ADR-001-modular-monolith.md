# ADR-001: Adopt Modular Monolith Architecture

## 1. Context

TradeFlow QE requires a maintainable application architecture that supports trade capture, validation, lifecycle processing, reconciliation and exception management.

The project is initially a portfolio and learning platform. Its architecture must support incremental development, reliable testing and clear separation of responsibilities without introducing unnecessary infrastructure complexity.

## 2. Decision

We will adopt a **Modular Monolith Architecture** for the initial release.

The application will have clearly separated components:

- React frontend
- FastAPI application and API layer
- Domain and business logic
- PostgreSQL persistence
- Simulated downstream integration adapters
- Playwright automation framework

The backend will own business rules, authorisation and workflow orchestration.

## 3. Alternatives Considered

### Microservices Architecture

Not selected because:

- Introduces additional deployment complexity.
- Requires service-to-service communication.
- Adds infrastructure and operational overhead.
- Is unnecessary for the initial project scope.

### Fully Layered Monolithic Application Without Module Boundaries

Not selected because:

- Can lead to tightly coupled components.
- Makes business responsibilities harder to isolate.
- Reduces clarity as functionality grows.

## 4. Consequences

### Positive

- Simpler local development and execution.
- Clear separation of application responsibilities.
- Easier debugging and test execution.
- Supports incremental feature delivery.
- Simulated integrations can later be replaced through adapters.

### Trade-offs

- Components share a deployment unit.
- Module boundaries must be maintained through engineering discipline.
- Independent service scaling is not available initially.

## 5. Future Considerations

Microservices or distributed infrastructure may be considered if future requirements justify independent deployment, scaling or operational ownership.

No such requirement exists for the initial release.

## 6. Conclusion

A modular monolith provides the appropriate balance between simplicity, maintainability and extensibility for TradeFlow QE.