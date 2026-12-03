# TradeFlow QE – Test Scenario Catalogue

## 1. Purpose

Define the initial test scenarios for validating trade processing, reconciliation, exception management and application security.

All test data must be synthetic.

## 2. Scenario Catalogue

| ID | Test Scenario | Category | Priority |
|---|---|---|---|
| TC-001 | Valid equity buy trade completes lifecycle | Happy Path | P0 |
| TC-002 | Valid equity sell trade completes lifecycle | Happy Path | P1 |
| TC-003 | Missing mandatory instrument field is rejected | Validation | P0 |
| TC-004 | Zero or negative quantity is rejected | Validation | P0 |
| TC-005 | Non-positive price is rejected | Validation | P0 |
| TC-006 | Unsupported currency is rejected | Validation | P1 |
| TC-007 | Unknown or inactive counterparty is rejected | Validation | P1 |
| TC-008 | Duplicate idempotency key does not duplicate processing | Idempotency | P0 |
| TC-009 | Downstream timeout creates retryable outcome | Resilience | P1 |
| TC-010 | Downstream HTTP 500 creates expected exception | Resilience | P1 |
| TC-011 | Duplicate downstream event is handled safely | Resilience | P1 |
| TC-012 | Quantity mismatch creates reconciliation exception | Reconciliation | P0 |
| TC-013 | Matching downstream record completes reconciliation | Reconciliation | P0 |
| TC-014 | Operations Analyst can add investigation note | Permissions | P0 |
| TC-015 | Trader cannot resolve exception | Permissions | P0 |
| TC-016 | Supervisor can assign and resolve with reason | Exception Workflow | P0 |
| TC-017 | Resolution without reason is rejected | Exception Workflow | P0 |
| TC-018 | Reopened exception retains previous resolution history | Audit | P1 |
| TC-019 | Lifecycle event history is ordered and attributable | Audit | P0 |
| TC-020 | Unauthenticated user cannot access protected API/UI | Security | P0 |

## 3. Additional Automation Scenarios

The following scenarios will be added as the application evolves:

- Login with invalid credentials.
- Logout invalidates the session.
- Trade search by trade ID.
- Trade filtering by status and counterparty.
- Trade details match API representation.
- Exception queue filtering and sorting.
- Unauthorised direct API requests are rejected.
- Health endpoint returns expected response.
- Readiness endpoint verifies database connectivity.
- Cross-browser smoke execution.

These are additional proposed scenarios, not part of the original 20-scenario baseline.

## 4. Test Execution Layers

| Layer | Scenario Focus |
|---|---|
| API | Validation, permissions, idempotency |
| UI | Login, trade capture, exception workflows |
| Integration | Database, downstream simulation, reconciliation |
| E2E | Complete trade lifecycle |
| Cross-layer | API and UI data consistency |

## 5. Test Execution Status

All scenarios begin with status **Not Implemented**.

Execution status will be maintained as:

- Not Implemented
- Implemented
- Passed
- Failed
- Blocked

## 6. Test Data Guidelines

- Use fictional counterparties and instruments.
- Generate unique trade identifiers.
- Avoid hardcoded shared test records.
- Use deterministic failure scenarios.
- Ensure repeatable test execution.

**Baseline:** 20 initial synthetic test scenarios.