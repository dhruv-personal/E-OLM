# SEN4013 – Software Verification & Validation Project Report
## Applying V&V Techniques to an Online Book Lending System (E-OLM)


## 1. Introduction - Emin
### 1.1 Purpose
### 1.2 Project Overview (Online Book Lending System)
### 1.3 Team Responsibilities

## 2. Part 1 – Review of Automated V&V Tools - Emin
### 2.1 Tool Categories & Evaluation Criteria
### 2.2 Selected Tools & Rationale
### 2.3 Comparison Summary

## 3. Validation - Samet
### 3.1 Objectives & Scope
### 3.2 Assumptions & Constraints
### 3.3 User Stories / Use Cases
### 3.4 Acceptance Criteria (Given/When/Then)
### 3.5 Traceability Matrix (Req → Test)

## 4. Verification - Selin and Feyzanur
### 4.1 Static Analysis Results
### 4.2 Test Strategy (Unit/Integration/E2E)
#### Test pyramid & goals
We follow a **test pyramid** approach to balance confidence and cost:
- **Unit tests (majority):** fast feedback, isolate business logic and small components.
- **Integration tests (some):** verify multiple components working together (views + DB + forms/models).
- **E2E / system tests (few):** validate critical user journeys from a user perspective.

**Goals**
- Catch defects early with fast unit tests.
- Protect core user flows (auth, search, borrow/return) with higher-level tests.
- Keep tests deterministic and repeatable (stable test data, isolated environment).
- Run automatically in CI on each PR (tests + coverage).

#### What is tested at each level (module → level mapping)

| Area / Module (E-OLM) | Unit Tests | Integration Tests | E2E / System Tests |
|---|---|---|---|
| Authentication (login/logout/register) | input validation, helper funcs, permission checks | auth views with DB, session behavior | register → login → logout (smoke) |
| Book catalogue & search | query/filters logic, model methods | list/detail/search views with DB | search a book → open details |
| Borrow/Return workflow | business rules (availability, status changes) | views/endpoints + DB updates | login → borrow/issue → return |
| User/Profile management | form validation, utility functions | profile update view + DB | update profile (optional smoke) |
| Admin/Librarian operations | role/permission checks | create/update book & user via views | librarian creates a book (optional) |

#### Test data & environment
- Use an isolated **test database** (Django test DB / SQLite) so tests do not affect real data.
- Use **fixtures / factories** where needed to create users, books, and transactions consistently.

#### Execution & CI
- Tests are executed locally and in **GitHub Actions** on each pull request.
- CI runs: **tests + coverage** (and optionally lint/static checks) to prevent regressions.

#### Entry/Exit criteria
A change is acceptable when:
- All unit/integration tests pass in CI.
- Critical user journeys (auth + search + borrow/return) are covered by at least smoke-level scenarios.
- No new failures are introduced and coverage does not drop significantly for cr

### 4.3 Structural Testing (Coverage/Mutation)
### 4.4 Lightweight Formal Model / Invariants (Optional)

## 5. Test Results - Aygül
### 5.1 Functional Test Cases (EP/BVA/Decision Table/State)

Below is a functional test set covering EP/BVA, Decision Table, and State-based testing for key E-OLM user journeys (auth, book management, borrow/return).

##### 5.1.1 EP/BVA Test Cases (inputs & boundaries)

| ID | Technique | Feature | Preconditions | Test Data | Steps | Expected Result |
|---|---|---|---|---|---|---|
| TC-5.1-01 | BVA | Register - username length | None | username length = 0 | Open Register → submit empty username | Validation error shown, user not created |
| TC-5.1-02 | BVA | Register - username length | None | username length = 1 (min) | Register with 1-char username | Account created successfully |
| TC-5.1-03 | BVA | Register - username length | None | username length = max allowed (e.g., 150) | Register with max-length username | Account created successfully |
| TC-5.1-04 | BVA | Register - username length | None | username length = max+1 | Register with max+1 length | Validation error, user not created |
| TC-5.1-05 | EP | Register - email format | None | email = "abc" (invalid) | Register with invalid email | Validation error for email |
| TC-5.1-06 | EP | Login | User exists | correct username/password | Login | User redirected to dashboard / session created |
| TC-5.1-07 | EP | Login | User exists | wrong password | Login with wrong password | Login fails, error message shown |
| TC-5.1-08 | BVA | Add Book - availableCopies | Librarian/admin role | availableCopies = 0 | Add book with 0 copies | Book saved (if allowed) but borrow should be blocked (see decision table) |
| TC-5.1-09 | BVA | Add Book - availableCopies | Librarian/admin role | availableCopies = 1 | Add book with 1 copy | Book saved; borrow should be allowed for eligible user |
| TC-5.1-10 | BVA | Add Book - availableCopies | Librarian/admin role | availableCopies = -1 | Add book with -1 copies | Validation error, book not saved |
| TC-5.1-11 | EP | Search - keyword | Books exist | keyword matches a title | Search by keyword | Matching books listed |
| TC-5.1-12 | EP | Search - empty query | Books exist | query empty | Click search with empty query | Either show all books or show validation message (consistent behavior) |

##### 5.1.2 Decision Table Test Cases (Borrow rules)

Decision factors used:
- F1: User logged in?
- F2: Book copy available? (availableCopies > 0)
- F3: User has overdue loan?
- F4: User reached max active loans? (e.g., limit L)

Actions:
- A1: Borrow allowed (create Loan, decrement availableCopies)
- A2: Borrow denied (show message / no DB change)

| Rule | F1 Logged in | F2 Available | F3 Overdue | F4 Max loans reached | Expected |
|---|---|---|---|---|---|
| R1 | No | - | - | - | A2 (must login) |
| R2 | Yes | No | - | - | A2 (no copies available) |
| R3 | Yes | Yes | Yes | - | A2 (overdue blocks borrowing) |
| R4 | Yes | Yes | No | Yes | A2 (loan limit reached) |
| R5 | Yes | Yes | No | No | A1 (borrow succeeds) |

Decision-table test cases:
| ID | Technique | Feature | Preconditions | Steps | Expected Result |
|---|---|---|---|---|---|
| TC-5.1-13 | Decision Table (R1) | Borrow | User not logged in | Try to borrow a book | Borrow denied; redirected to login / error shown |
| TC-5.1-14 | Decision Table (R2) | Borrow | Logged in; availableCopies=0 | Try to borrow | Borrow denied; no Loan created; availableCopies unchanged |
| TC-5.1-15 | Decision Table (R5) | Borrow | Logged in; availableCopies>0; no overdue; below limit | Borrow | Loan created; availableCopies decremented by 1 |

##### 5.1.3 State-based Test Cases (Borrow/Return state machine)

State model (per book copy/loan):
- Available --borrow--> Borrowed
- Borrowed --return--> Available

| ID | Technique | Scenario | Preconditions | Steps | Expected Result |
|---|---|---|---|---|---|
| TC-5.1-16 | State | Valid transition: Available→Borrowed→Available | Copy is Available; user eligible | Borrow the copy → Return the copy | States change correctly; loan opened then closed; counts updated |
| TC-5.1-17 | State | Invalid transition: Borrow when already Borrowed | Copy is already Borrowed (active loan exists) | Attempt borrow again | Operation blocked; no new loan; informative error |
| TC-5.1-18 | State | Invalid transition: Return when already Available | Copy is Available (no active loan) | Attempt return | Operation blocked or no-op; system stays consistent |

Notes:
- Exact UI routes/messages may differ; assertions should focus on database effects (Loan created/closed) and inventory counters (availableCopies).
- These cases are designed to be implementable in Django tests (pytest/Django test client) and traceable via IDs.

### 5.2 Structural Results (Coverage, Mutation)
### 5.3 Defects Found (List + severity + status)

## 6. Test Incidents - Aygül
### 6.1 Resolved Test Incidents
### 6.2 Unresolved Test Incidents (Known limitations)

## 7. Recommendations - All
### 7.1 Improvements to code/design
### 7.2 Improvements to test suite & automation
### 7.3 Future work

## Appendix
- Tool configs, pipeline YAML, raw coverage report, screenshots, logs, etc.
