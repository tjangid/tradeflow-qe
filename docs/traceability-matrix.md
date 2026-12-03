# TradeFlow QE – Requirements Traceability Matrix

## 1. Purpose

This matrix links functional requirements to planned test scenarios and automation layers.

It will be updated as requirements are implemented and tests are executed.

## 2. Traceability

| Requirement | Test Scenario | Test Layer | Priority |
|---|---|---|---|
| FR-001 | TC-020 – Unauthenticated access rejected; login/logout | API / UI | P0 |
| FR-002 | TC-014, TC-015 – Role permission checks | API / UI | P0 |
| FR-003 | TC-001, TC-002 – Valid trade creation | API / UI | P0 |
| FR-004 | TC-003 to TC-007 – Trade validation | API | P0 |
| FR-005 | Trade search and filtering | API / UI | P1 |
| FR-006 | Trade details verification | API / UI | P1 |
| FR-007 | TC-019 – Lifecycle event history | API / Integration | P0 |
| FR-008 | TC-001, TC-009, TC-010 – Processing outcomes | Integration / E2E | P0 |
| FR-009 | TC-008 – Duplicate idempotency key | API / Integration | P0 |
| FR-010 | TC-012, TC-013 – Reconciliation | API / Integration | P0 |
| FR-011 | Exception queue search and filtering | API / UI | P1 |
| FR-012 | TC-014 – Investigation note | API / UI | P0 |
| FR-013 | TC-016 – Exception assignment | API / UI | P0 |
| FR-014 | TC-016, TC-017 – Exception resolution | API / UI | P0 |
| FR-015 | TC-018 – Exception reopening | API / UI | P1 |
| FR-016 | TC-018, TC-019 – Audit history | API / Integration | P0 |
| FR-017 | TC-009 to TC-012 – Scenario controls | API / Integration | P1 |
| FR-018 | Health and readiness checks | API | P1 |

## 3. Non-Functional Traceability

| Requirement | Verification Approach |
|---|---|
| NFR-001 Maintainability | Code review and architecture review |
| NFR-002 Testability | Stable locators, fixtures and data builders |
| NFR-003 Reliability | Repeated execution and no arbitrary sleeps |
| NFR-004 Security | Secret scanning and authorisation tests |
| NFR-005 Auditability | Event and audit record verification |
| NFR-006 Accessibility | Semantic checks and accessibility review |
| NFR-007 Portability | macOS and Linux execution |
| NFR-008 Observability | Log and correlation ID verification |
| NFR-009 Performance | Baseline measurements |
| NFR-010 Data Safety | Synthetic data and repository review |

## 4. Coverage Status

| Metric | Initial Status |
|---|---|
| Functional requirements identified | 18 |
| Functional requirements mapped | 18 |
| Test execution completed | 0 |
| Automated coverage | Pending implementation |

## 5. Maintenance

Each new requirement or change must be linked to:
- A GitHub issue
- One or more test scenarios
- An appropriate automation layer
- Execution evidence

**Note:** Mapping indicates planned coverage, not completed or passed tests.