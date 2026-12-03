# TradeFlow QE – Solution Architecture

## 1. Overview

TradeFlow QE follows a **Modular Monolith Architecture** for its initial implementation.

The platform consists of a React frontend, Python FastAPI backend, PostgreSQL database and simulated downstream processing services.

The architecture prioritises maintainability, testability and incremental delivery.

## 2. Technology Stack

| Layer | Technology |
|---|---|
| Web Client | React + TypeScript |
| API / Application | Python + FastAPI + Pydantic |
| Domain | Python modules |
| Persistence | PostgreSQL + SQLAlchemy |
| Automation | Playwright Test + TypeScript |
| Delivery | GitHub Actions |
| Integration | Deterministic simulated services |

## 3. Architecture Components

### 3.1 Frontend

React + TypeScript provides:

- Trade capture screens
- Trade search and details
- Lifecycle monitoring
- Exception management
- Role-aware navigation and controls

The frontend communicates with the backend through HTTP/JSON APIs.

### 3.2 Backend

FastAPI handles:

- REST API endpoints
- Request validation
- Authentication and authorisation
- Business workflow orchestration
- Response schemas
- Integration with downstream simulators

### 3.3 Domain Layer

The domain layer owns business rules, including:

- Trade validation
- Trade lifecycle transitions
- Exception state management
- Reconciliation comparisons
- Domain-level error handling

### 3.4 Persistence Layer

PostgreSQL stores:

- Users and roles
- Trades
- Counterparties
- Lifecycle events
- Downstream records
- Reconciliation results
- Exceptions
- Audit events

SQLAlchemy will provide database interaction and migrations.

### 3.5 Integration Adapters

Simulated downstream services provide deterministic outcomes.

Supported scenarios include:

- Successful processing
- Timeout
- Server error
- Duplicate event
- Reconciliation mismatch

These adapters allow failure scenarios to be tested without connecting to real external systems.

### 3.6 Automation Layer

Playwright Test with TypeScript validates:

- UI workflows
- API contracts
- Role-based permissions
- End-to-end trade processing
- Cross-layer business outcomes

## 4. Trade Lifecycle – Runtime Flow

1. User authenticates through the frontend.
2. Frontend submits a trade request to FastAPI.
3. Backend validates the request and business rules.
4. Trade and initial lifecycle event are persisted.
5. Processing orchestration invokes simulated downstream adapters.
6. Adapter outcomes generate lifecycle events and downstream records.
7. Reconciliation compares internal and downstream trade attributes.
8. Exceptions are created when processing or reconciliation fails.
9. Frontend displays the updated trade status and event history.
10. Playwright validates the expected business outcomes.

## 5. Architecture Principles

- Business rules belong in the backend.
- Keep UI, API, domain and persistence concerns separated.
- Use typed API contracts.
- Use interfaces and adapters for simulated integrations.
- Maintain correlation IDs across requests and events.
- Protect QA scenario controls through backend authorisation.
- Prefer simple synchronous orchestration initially.

## 6. Security and Data Policy

- Use synthetic data and fictional entities only.
- Never commit credentials or secrets.
- Enforce authorisation in the backend.
- Do not expose sensitive configuration in API responses.
- Audit material user and system actions.

## 7. Architectural Evolution

The initial implementation will remain a modular monolith.

Distributed infrastructure, microservices and real downstream integrations are explicitly deferred until justified by future requirements.

---

**Document status:** Baseline Architecture  
**Project:** TradeFlow QE  
**Version:** 1.0