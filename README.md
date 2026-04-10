# SQA TestSuite

A comprehensive, structured test case library covering 550 test cases across authentication, registration, UI/UX, security, performance, accessibility, and more.

---

## Overview

The SQA TestSuite is a hand-crafted collection of test cases designed to provide broad coverage for modern web applications. Each test case is categorised, prioritised, and tagged by authentication state, making it easy to plan, filter, and track testing cycles.

| Metric | Value |
|---|---|
| Total Test Cases | 550 |
| Categories | 16 |
| Priority Levels | 4 (Critical, High, Medium, Low) |
| Auth States | Authenticated, Unauthenticated, Both |

---

## Categories

| Category | Test Cases | Description |
|---|---|---|
| Authentication | TC001–TC015 | Login, logout, password reset, session handling, lockout |
| Registration | TC016–TC028 | Sign-up flows, validation, email verification |
| User Profile | TC029–TC040 | Profile view/edit, avatar upload, privacy settings |
| Search | TC041–TC053 | Keyword search, filters, sorting, pagination |
| Forms | TC054–TC066 | Field validation, file upload, duplicate submission prevention |
| API | TC067–TC078 | HTTP status codes, CRUD operations, rate limiting, integrations |
| Security | TC079–TC092 | XSS, SQL injection, CSRF, HTTPS, JWT, file upload safety |
| UI/UX | TC093–TC105 | Performance, responsive layout, accessibility, error messages |
| Database | TC106–TC116 | Persistence, constraints, cascades, exports, audit logs |
| Notifications | TC117–TC125 | Email delivery, in-app notifications, preferences, deduplication |
| Payments | TC126–TC135 | Card processing, refunds, PCI-DSS compliance |
| Performance | TC136–TC143 | Load time, concurrency, caching, query optimisation |
| Cross-Browser | TC144–TC150 | Chrome, Firefox, Safari, Edge, iOS, Android |
| Access Control | TC151–TC175 | Guest access, protected routes, OAuth, CORS, rate limiting |
| Authenticated Flow | TC176–TC210 | CRUD ownership, RBAC menus, 2FA, API keys, team management |
| RBAC | TC211–TC230 | Admin capabilities, role enforcement, cross-tenant isolation |
| Session | TC231–TC250 | Session lifecycle, cookie flags, fixation, concurrent sessions |
| GUI Testing | TC251–TC400 | Visual layout, components, responsive design, interactions, charts |
| Non-Functional | TC401–TC550 | Core Web Vitals, load testing, HA, security scanning, GDPR, CI/CD |

---

## Test Case Structure

Each test case includes the following fields:

```
TC[ID]  Title
        Description / expected outcome
        Category | Auth State | Priority | Status
```

**Example:**

```
TC001   Valid login with correct credentials
        Email + password → dashboard
        Authentication | BOTH | CRITICAL | PENDING
```

---

## Priority Levels

| Priority | Description |
|---|---|
| **CRITICAL** | Core functionality; blocking if failed. Must pass before release. |
| **HIGH** | Important features with significant user impact. Should pass before release. |
| **MEDIUM** | Standard functionality. Acceptable to defer with documented risk. |
| **LOW** | Minor enhancements or edge cases. Can be deferred to a later cycle. |

---

## Authentication States

| Tag | Meaning |
|---|---|
| `AUTHENTICATED` | Test must be run as a logged-in user |
| `UNAUTHENTICATED` | Test must be run as a guest / logged-out user |
| `BOTH` | Test should be run in both states |

---

## Test Statuses

| Status | Meaning |
|---|---|
| `PENDING` | Not yet executed |
| `PASS` | Executed and passed |
| `FAIL` | Executed and failed — raise a defect |
| `SKIP` | Deliberately skipped (document reason) |

---

## Running a Test Cycle

1. **Filter** test cases by category, priority, and auth state relevant to your sprint or release scope.
2. **Execute** each test case manually or via automation, following the described steps.
3. **Update** the status of each case to `PASS`, `FAIL`, or `SKIP`.
4. **Log defects** for any `FAIL` results, linking the defect ID back to the test case.
5. **Report** overall progress using the pass/fail/skip/pending counts.

### Recommended Execution Order

For a full regression cycle, execute in this order:

1. **CRITICAL** tests across all categories (blocking gate)
2. **Access Control** and **Security** (risk-highest first)
3. **Authentication** and **Session** (foundational flows)
4. **API** and **Database** (backend integrity)
5. **Authenticated Flow** and **RBAC** (role and permission coverage)
6. **Forms**, **Search**, **Payments**, **Notifications** (feature coverage)
7. **GUI Testing** and **UI/UX** (visual and interaction quality)
8. **Non-Functional** (performance, scalability, compliance, DevOps)
9. **Cross-Browser** (compatibility sweep)
10. **HIGH / MEDIUM / LOW** remaining tests

---

## Coverage Highlights

### Security
- OWASP Top 10 coverage (TC079–TC092, TC441–TC442)
- XSS, SQL injection, CSRF, JWT tampering, directory traversal
- PCI-DSS card data handling (TC135)
- GDPR / data privacy compliance (TC511–TC520)
- TLS enforcement, secrets management, container scanning (TC443–TC450, TC534–TC538)

### Accessibility
- WCAG 2.1 Level AA automated scan (TC491)
- Screen reader compatibility (TC492–TC494, TC099)
- Keyboard-only navigation (TC495)
- Color contrast, ARIA live regions, heading hierarchy (TC496–TC499)

### Performance
- Core Web Vitals: LCP, FCP, CLS, FID, TTFB (TC401–TC405)
- Load testing: 500 and 2000 concurrent users (TC411–TC412)
- Soak test (12-hour memory stability) (TC415)
- Auto-scaling and horizontal scaling validation (TC431–TC432)

### Reliability
- RPO < 1 hour, RTO < 4 hours (TC429–TC430)
- 99.9% uptime SLA (TC421)
- Chaos engineering: pod kill and network partition (TC526–TC527)
- Blue-green deployment with zero downtime (TC532)

---

## Contributing

When adding new test cases:

- Assign the next sequential ID (`TC551`, `TC552`, …)
- Follow the existing title/description format
- Assign an appropriate **Category**, **Auth State**, and **Priority**
- Set initial status to `PENDING`
- For security or RBAC cases, cross-reference related existing tests to avoid duplication

---

## License

This test suite is intended for internal QA use. Adapt freely for your project's needs.