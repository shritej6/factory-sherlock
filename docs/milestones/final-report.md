# Factory Sherlock: A MySQL Database Application for Manufacturing Quality Investigation

**Author:** Shritej Gunda (individual project)
**Course:** CS3320 Database Systems, Milwaukee School of Engineering
**Instructor:** Dr. Chibuzo Ukegbu
**Submission:** Final Report, Final Term Project
**Date:** December 2026
**Repository:** https://github.com/shritej6/factory-sherlock (main branch)

## Abstract

A small machine shop keeps its production, machine, inspection, and material records in different places. When the defect rate on one machine increases, an engineer must connect these records by hand to find what changed, where, and when. Factory Sherlock keeps all of these records in one normalized MySQL 8.4 database and turns the investigation into SQL queries that run on demand. The schema has 17 tables, three many-to-many junction tables, and 14 named CHECK constraints. Fourteen documented SQL files use common table expressions, window functions, LATERAL joins, ROLLUP, and EXISTS. A FastAPI back end applies the business rules in request-scoped transactions. A React front end shows each piece of evidence with the exact SQL that produced it. A deterministic simulator creates the demonstration data. The system has 481 back-end tests, 118 front-end tests, and 9 browser tests, and five continuous integration workflows run them against MySQL. This report describes the design decisions, the queries, the rules, the security and test evidence, and how AI assistance was used and verified.

**Keywords:** relational database design, MySQL, normalization, SQL window functions, transactions, quality investigation, traceability, AI-assisted development

## 1. Introduction

### 1.1 Problem

A machining line makes data at four points: the production schedule, the machines, the inspection station, and the material receiving dock. When the defect rate on one machine increases, the quality engineer must answer four questions. Which batches are affected? Did a machine event occur before the change? Do the failed batches share a material lot? Which customer orders are at risk?

In a small shop, people answer these questions with spreadsheets. This work is slow and the result is difficult to check. The data model behind the questions is a relational problem. Orders, batches, units, inspections, machines, events, and lots connect through foreign keys. The questions are joins, aggregations, and window functions over these connections.

### 1.2 Intended users

| Role | Account | Main tasks |
|------|---------|------------|
| Quality engineer | ENGINEER | Create orders, products, machines, and material lots; open and close investigations; quarantine lots and batches; run the simulator; all operator tasks |
| Production operator | OPERATOR | Release orders, start and complete batches, record inspections, import CSV files, change machine status, run the overdue check |
| Plant supervisor | VIEWER | Read every screen |
| Administrator | ADMIN | All engineer and operator tasks; no route is reserved for the administrator only |

### 1.3 Minimum viable project and stretch goals

The proposal fixed the MVP before any code was written. The MVP has five data modules and a dashboard. The modules are:

- reference data and accounts;
- orders, batches, units, and material use;
- inspections, defects, and alerts;
- the deterministic simulation;
- traceability, quarantine, and the investigation case board.

Stretch goals stayed separate: an animated factory floor, a fault-injection panel, narrative summaries, a Docker image, and a hosted demonstration. The MVP is complete. Of the stretch goals, only the Docker path exists, and the Compose Smoke workflow verifies it. Section 9 describes how the scope changed after the proposal.

### 1.4 Scope against the course minimum

| Requirement (individual project) | Course minimum | Factory Sherlock |
|---|---|---|
| Meaningful MySQL tables | 4 | 17 |
| Many-to-many relationships | 1 | 3 |
| Substantial CRUD areas | 2 | 6 (catalog, production, quality, traceability, investigations, analytics) |
| Non-trivial queries | 5 | 14 SQL files |
| Meaningful business rules | 1 | 82 documented rules (BR-xx) |
| Complete database-backed workflows | 1 | 5 (production, quality, simulation, traceability, investigation) |

## 2. Architecture and Technology Stack

### 2.1 Architecture

Factory Sherlock is a modular monolith: one FastAPI process, one React application, and one MySQL database. The back end has layers. Route modules validate requests and check roles. Services apply the business rules. A domain layer holds the state machines and the measurement rule, without database access. The data-access layer loads SQL files and runs them with bound parameters.

![Figure 1. Back-end components and the path of a request from the React application to MySQL.](figures/final-report-architecture.png)

A mutation follows three steps:

1. A route validates the request body with a Pydantic schema and finds the current user and role.
2. A service applies the business rules and writes through SQLAlchemy models.
3. The request-scoped session commits on success. Any error rolls back the full transaction, and the API returns a typed JSON error with a request ID.

An analytical read follows a different path. The service loads the SQL text from `database/queries` and runs it through the query runner. Thus the SQL files are both the runtime code and the query documentation.

### 2.2 Technology stack

| Layer | Choice | Reason |
|-------|--------|--------|
| Database | MySQL 8.4 | The course requires MySQL. Version 8.4 supports CHECK constraints, window functions, CTEs, LATERAL joins, ROLLUP, and JSON columns. |
| Migrations | Alembic | Three versioned migrations, each with a downgrade. They are the source of the schema. |
| Back end | Python 3.13, FastAPI, SQLAlchemy 2, Pydantic v2 | Typed request models, automatic OpenAPI documentation, explicit transaction control, and raw SQL support. |
| Authentication | PyJWT, bcrypt | Signed tokens and password hashes without an external service. |
| Front end | React 19, TypeScript, Vite, Tailwind CSS, TanStack Query, Recharts | Typed components, cached data fetches, and charts from plain data arrays. |
| Tests | pytest, Vitest, Testing Library, Playwright | Tests at the unit, API, database, component, and browser levels. |
| Integration | GitHub Actions | Five workflows on each push and pull request, with a MySQL 8.4 service container. |

All components are free and run on a laptop.

## 3. Database Design

### 3.1 Entity relationship diagram

![Figure 2. Entity relationship diagram: 17 tables, with three junction tables (batch_materials, inspection_defects, investigation_batches).](figures/final-report-erd.png)

The main relationships are as follows:

- A product defines its specifications. Each specification is one row with a target value and a tolerance.
- An order references a product and, optionally, a machine. Batches fulfil the order, and each batch produces serialized units.
- Batches consume material lots through `batch_materials`, which stores the quantity used.
- An inspection measures one unit against one specification. Defect types classify the inspection through `inspection_defects`.
- Machines log events: state changes, tool wear, calibration, maintenance, and downtime.
- An investigation collects evidence rows and flags batches through `investigation_batches`. Alerts reference machines or orders, and users acknowledge them.

### 3.2 Normalization

Each table has a single-column surrogate primary key, except the three junction tables. A junction table uses its two foreign keys as a composite primary key, because the pair is the identity of the row. The same key is also the index for the traceability joins.

The design removes repeating groups. Specifications are rows in `product_specifications`, not columns in `products`, so a new characteristic needs a new row, not a schema change. Defects are rows in `inspection_defects`, not a delimited text field. No partial dependencies exist: in `batch_materials`, `quantity_used` depends on the batch and the lot together. No transitive dependencies exist: a machine name is only in `machines`, and a supplier is only in `material_lots`. All 17 tables are in third normal form.

Two exceptions are intentional and documented. First, each inspection stores its pass or fail result. The result can be calculated again from the measurement, but a stored result stays correct if an engineer later changes a tolerance. Second, `production_orders.quantity_completed` is a stored total. The service changes it with one atomic UPDATE, and a CHECK constraint keeps it at or below the planned quantity.

### 3.3 Keys and constraints

The database enforces each rule that it can express. ENUM columns restrict each status to its known values. UNIQUE keys protect the business identifiers: usernames, codes, lot numbers, order numbers, batch numbers, and serial numbers. Composite UNIQUE keys stop duplicates, for example one inspection per unit per specification.

Fourteen named CHECK constraints protect the remaining rules. Table 1 shows a selection.

| Constraint | Table | Rule |
|---|---|---|
| ck_spec_tolerance_positive | product_specifications | tolerance > 0 |
| ck_order_completed_within_planned | production_orders | quantity_completed <= quantity_planned |
| ck_batch_completed_after_start | production_batches | completed_at is null or not before started_at |
| ck_batch_quarantine_reason | production_batches | a reason exists exactly when the status is QUARANTINED |
| ck_event_state_pair | machine_events | a STATE_CHANGE event carries its new state; other events do not |
| ck_investigation_window_order | investigations | window_end > window_start |
| ck_investigation_closed | investigations | closed_at is set exactly when the status is CLOSED |

**Table 1.** Selected CHECK constraints (7 of 14).

### 3.4 Delete behavior

Each foreign key has an explicit delete rule:

- RESTRICT protects history. You cannot delete a machine, order, batch, unit, lot, specification, or defect type that has recorded activity.
- CASCADE applies only to rows that have no meaning alone. Examples are the specifications of a product, the evidence cards of an investigation, and the defect links of an inspection.
- SET NULL keeps a row when an optional reference disappears, for example the user who acknowledged an alert.

### 3.5 Indexes

Each index has a named query that uses it, and EXPLAIN confirms the use. Examples:

- `(machine_id, occurred_at)` on `machine_events` serves rule R4, which reads the events of one machine before the onset hour.
- `(machine_id, started_at)` on `production_batches` serves the defect-rate comparison and the batch review query.
- `(inspected_at, result)` on `inspections` serves the time-window filters.
- The composite UNIQUE key `(unit_id, specification_id)` on `inspections` enforces one measurement per unit per characteristic. It is also the index for each unit-to-inspection join.

The third migration added five list-order indexes, such as `(created_at, id)`. These indexes let the paginated lists sort without a filesort.

### 3.6 Transactions

Each request uses one database session. The session commits only after the full request succeeds. Two workflows show why this matters:

- **Batch creation (BR-55).** The order status change, the batch, its material links, and its units are written together. If one material lot is not available, MySQL keeps none of these rows.
- **Lot quarantine (BR-83).** The lot becomes QUARANTINED. Each batch that used the lot also becomes QUARANTINED, and the system records one CRITICAL alert. These changes occur in one transaction.

The overdue-order check also uses `SELECT ... FOR UPDATE`. Two checks at the same time therefore cannot raise duplicate alerts.

## 4. Non-Trivial Queries

### 4.1 Query catalogue

Fourteen SQL files are in `database/queries`. Each file starts with a header: the business question, the tables, the techniques, the parameters, and EXPLAIN notes. The application loads the files by name at runtime.

| Query | Business question | Main techniques |
|---|---|---|
| 01 machine_defect_rate_comparison | Which machines have a defect rate above the fleet rate? | CTE, LEFT JOIN, SUM OVER, RANK, NULLIF |
| 02 production_performance | Is each order on time, late, or overdue? | Joins, TIMESTAMPDIFF, CASE |
| 03 recurring_defects | Which defect types recur on each machine? | Two junction tables, SUM OVER PARTITION BY, DENSE_RANK |
| 04 material_lot_forward_trace | Which batches, units, and orders did a lot reach? | Eight-table join, COUNT DISTINCT with CASE |
| 05 unit_backward_trace | Where did a serial number come from? | Join chain, correlated GROUP_CONCAT |
| 06 quality_after_machine_events | Did the defect rate change after a machine event? | LATERAL derived tables, INTERVAL arithmetic |
| 07 order_completion_summary | Planned against completed units, with subtotals | GROUP BY WITH ROLLUP, GROUPING() |
| 08 batches_requiring_review | Which batches exceed the threshold and have no investigation? | CTE, EXISTS, optional parameter |
| 09 daily_production_trend | Units made and failed per machine per day | Date buckets, conditional aggregation |
| 10 characteristic_control_chart | Which batch means fall outside three-sigma limits? | Window functions, pooled standard deviation |
| defect_onset | In which hour did the defect rate first increase? | DATE_FORMAT buckets, LAG, cumulative SUM OVER |
| hourly_defect_rates | Hourly rates as input to the CUSUM rule | Aggregation per hour |
| machine_events_before_onset | Which events occurred before the onset? | Composite index range scan, TIMESTAMPDIFF |
| shared_material_lots | Which lots do the flagged batches share? | Expanding IN parameter, GROUP_CONCAT |

**Table 2.** The fourteen SQL files and their techniques.

### 4.2 Example 1: machine defect-rate comparison

Query 01 compares each machine with the fleet. The CTE filters the inspections to the time window before the join to `machines`. The LEFT JOIN keeps a machine that has no inspections in the window. Window functions calculate the fleet rate and the rank in one pass.

```sql
WITH window_inspections AS (
    SELECT b.machine_id,
           COUNT(i.id)                         AS inspected,
           COALESCE(SUM(i.result = 'FAIL'), 0) AS failed
    FROM inspections i
    JOIN production_units   u ON u.id = i.unit_id
    JOIN production_batches b ON b.id = u.batch_id
    WHERE i.inspected_at >= :window_start
      AND i.inspected_at <  :window_end
    GROUP BY b.machine_id
)
SELECT m.code AS machine_code,
       COALESCE(wi.inspected, 0) AS inspected,
       COALESCE(wi.failed, 0)    AS failed,
       ROUND(wi.failed / NULLIF(wi.inspected, 0), 4) AS defect_rate,
       ROUND(SUM(wi.failed) OVER () / NULLIF(SUM(wi.inspected) OVER (), 0), 4)
           AS fleet_defect_rate,
       RANK() OVER (ORDER BY wi.failed / NULLIF(wi.inspected, 0) DESC)
           AS defect_rank
FROM machines m
LEFT JOIN window_inspections wi ON wi.machine_id = m.id
ORDER BY defect_rank, machine_code;
```

| machine_code | inspected | failed | defect_rate | fleet_defect_rate | defect_rank |
|---|---:|---:|---:|---:|---:|
| CNC-03 | 480 | 46 | 0.0958 | 0.0364 | 1 |
| CNC-02 | 440 | 3 | 0.0068 | 0.0364 | 2 |
| CNC-01 | 480 | 2 | 0.0042 | 0.0364 | 3 |

**Table 3.** Query 01 on the demonstration data (window 2026-11-01 to 2026-11-05).

EXPLAIN shows that the plan depends on the window size. With the full four-day window, all 1,400 inspections are inside the window. MySQL then reads the batches through `ix_production_batches_machine_time` and does not use the time index. With a one-hour window, MySQL does a range scan on `ix_inspections_time_result` (240 rows). Both plans are recorded in `docs/database/queries.md`.

### 4.3 Example 2: defect onset

The `defect_onset` query finds the hour when the defect rate of one machine started to increase. It groups the inspections into hourly buckets. LAG gives the rate of the previous hour, and a cumulative SUM OVER gives the running rate.

```sql
WITH hourly AS (
    SELECT DATE_FORMAT(i.inspected_at, '%Y-%m-%dT%H:00:00') AS bucket_start,
           COUNT(i.id)            AS inspected,
           SUM(i.result = 'FAIL') AS failed
    FROM inspections i
    JOIN production_units   u ON u.id = i.unit_id
    JOIN production_batches b ON b.id = u.batch_id
    WHERE b.machine_id = :machine_id
      AND i.inspected_at >= :window_start
      AND i.inspected_at <  :window_end
    GROUP BY bucket_start
)
SELECT bucket_start, inspected, failed,
       ROUND(failed / inspected, 4) AS defect_rate,
       ROUND(LAG(failed / inspected) OVER (ORDER BY bucket_start), 4)
           AS previous_bucket_rate,
       ROUND(SUM(failed) OVER (ORDER BY bucket_start)
             / SUM(inspected) OVER (ORDER BY bucket_start), 4) AS cumulative_rate
FROM hourly
ORDER BY bucket_start;
```

| bucket_start | inspected | failed | defect_rate | previous_bucket_rate | cumulative_rate |
|---|---:|---:|---:|---:|---:|
| 2026-11-02 08:00 | 80 | 0 | 0.0000 | 0.0000 | 0.0000 |
| 2026-11-02 09:00 | 80 | 1 | 0.0125 | 0.0000 | 0.0031 |
| 2026-11-02 10:00 | 80 | 13 | 0.1625 | 0.0125 | 0.0352 |
| 2026-11-02 11:00 | 80 | 31 | 0.3875 | 0.1625 | 0.0941 |

**Table 4.** Defect onset for CNC-03 (selected hours). The rate increases in the 10:00 hour.

Read together, the four investigation queries (the last four rows of Table 2) tell one story. The defect rate of CNC-03 started to increase in the 10:00 hour. A TOOL_WEAR event occurred 120 minutes before the onset hour. The flagged batches share material lots. The system reports these facts as associations in time, not as proof of cause.

## 5. Back End, Business Rules, Front End, and Integration

### 5.1 Business rules and state machines

The requirements document lists 82 business rules (BR-xx). Each rule names where it is enforced: in the schema, in a CHECK constraint, in the domain layer, or in a service. Three examples:

- **BR-60:** a measurement passes when the absolute difference between the measured value and the target is at or below the tolerance. Manual entry and CSV import call the same domain function, so both paths give the same result.
- **BR-31:** the planned quantity is between 1 and 100,000. The Pydantic schema and the CHECK constraint both enforce this rule.
- **BR-100:** an order is overdue when its due date is before the check date and its status is still open. The server clock gives the check date, so a client cannot choose it.

State changes follow transition tables in `backend/app/domain/state_machines.py`. For example, an order moves from PLANNED to RELEASED to IN_PROGRESS to COMPLETED. An illegal change returns HTTP 422 with the current state, the target state, and the allowed states. The simulator uses the same tables, so simulated history obeys the same rules as live operations.

### 5.2 Investigation engine

![Figure 3. Investigation workflow: the engineer opens a case, seven rules run SQL against MySQL, and each rule stores an evidence card.](figures/final-report-investigation.png)

When an engineer opens an investigation for a machine and a time window, seven rules run in sequence:

1. **R1** compares the defect rate of the machine with the fleet rate (query 01).
2. **R2** finds the defect types that recur on the machine (query 03).
3. **R3** finds the onset hour with LAG (`defect_onset`).
4. **R4** lists the machine events before the onset (`machine_events_before_onset`).
5. **R5** flags the batches above the review threshold that are not quarantined (query 08).
6. **R6** finds the material lots that the flagged batches share (`shared_material_lots`).
7. **R7** confirms the onset with a one-sided CUSUM test over hourly defect rates (`hourly_defect_rates`).

Each rule stores an evidence card in `investigation_evidence`. The card has a title, a short text, the query name, the exact SQL text, and the result rows as JSON. The rows are stored as a column list and value arrays, because MySQL reorders the keys of a JSON object.

### 5.3 Front end and integration

The React application has nine screens: overview, machine monitoring, production orders, production batches, quality inspection, investigations, material traceability, analytics, and simulation. The interface is a black control-panel layout with a status band that shows the state of each machine. TanStack Query caches the API data. Each list screen uses the paginated API envelope `{items, total, limit, offset}`.

![Figure 4. Investigation case board for CNC-03 as captured from the running application. Card R1 shows its rows and the SQL that produced them.](../media/screenshots/06-investigation-case-board.png)

The case board is the main feature of the project. An engineer can open any evidence card and read the SQL and the rows. Thus the database work is visible in the product itself. The analytics screen uses the same idea: each chart can show the query behind it. The control chart (Figure 5) draws three-sigma limits per subgroup, from query 10.

![Figure 5. X-bar control chart for one specification. Each subgroup has its own control limits, because the subgroup sizes are different.](../media/screenshots/11-analytics-control-chart.png)

The Playwright tests verify the integration from the browser through the API to MySQL. For example, `investigation.spec.ts` opens a case on CNC-03 and checks the evidence cards in order.

## 6. Security

| Control | Implementation |
|---|---|
| Parameterized queries | The SQL files use named parameters (`:window_start`). The query runner binds the values. No code joins user input into SQL text. |
| Server-side validation | Pydantic schemas reject unknown fields and values out of range. Request bodies over the limit return 413 before authentication. |
| Authentication | JWT (HS256) with required `exp`, `iat`, and `sub` claims. The secret must be at least 32 characters. bcrypt stores the passwords. |
| Authorization | Each mutating endpoint declares its allowed roles. The database row, not the token, decides if an account is active. |
| Login throttle | After five failed logins for one account within 15 minutes, the API returns 429 with a `Retry-After` header. |
| Least privilege | The application connects as `sherlock_app`. This user has privileges only on the two project schemas, and it cannot create users or read `mysql.user`. |
| Safe errors | Each error returns a typed JSON body with a request ID. Stack traces stay in the server log. |
| Credentials | Secrets are only in the untracked `.env` file. `.env.example` has placeholders. |

**Table 5.** Security controls.

The interface hides actions that a role cannot do. This is not the security control. The API and the database enforce each rule, and API tests send forbidden requests directly to prove it.

## 7. Testing

### 7.1 Test levels

| Suite | Location | Tests | What it covers |
|---|---|---:|---|
| Back-end unit | `backend/tests/unit` | 254 | State machines, quality rule, simulation, investigation rules, throttle, CSV parser, error mapping |
| Back-end API | `backend/tests/api` | 174 | Each API module against MySQL: roles, validation, duplicates, transitions, rollback, pagination |
| Back-end integration | `backend/tests/integration` | 53 | CHECK, UNIQUE, ENUM, and foreign key enforcement; indexes; all fourteen SQL files |
| Front end | `frontend/src` | 118 | Components, hooks, and chart calculations |
| End-to-end | `frontend/e2e` | 9 | Login, investigation, traceability and quarantine, role gating, SQL explorer |

**Table 6.** Test suites. The back-end tests run against a real MySQL test database, so constraints and transactions behave as in production.

The back-end suite reached 98 percent line coverage of the `app` package. The test matrix (`docs/testing/test-matrix.md`) has 34 rows. Each row gives the requirement, the setup, the action, the expected and actual results, the status, the evidence, the correction, and the responsible student. All 34 rows pass.

### 7.2 Failure cases

The tests cover the important failures, not only the successful paths:

- Invalid input returns 422 with the field names.
- A duplicate business key returns 409.
- A CHECK constraint violation (MySQL error 3819) returns 422 with the constraint name.
- An unauthorized action returns 403, and a missing token returns 401.
- A failed batch creation leaves no partial rows.
- A sixth failed login returns 429.

### 7.3 Defects found by tests

Tests found several real defects. A new API test showed that an alert timestamp had microseconds in the response but not in the database. A shared clock helper now removes the fractions. After the merge of the pagination change, eight API tests failed, because three other branches still expected plain arrays. The end-to-end suite found that an accessibility change had renamed two page landmarks that two specs used.

### 7.4 Continuous integration

Five GitHub Actions workflows run on each push and pull request: Backend CI, Frontend CI, Docs Lint, Compose Smoke, and End-to-End. Backend CI runs the full pytest suite against a MySQL 8.4 service container. The workflows use actions pinned to commit hashes and locked dependency installs, so each run is reproducible.

## 8. AI Decisions and Verification

### 8.1 How AI was used

The course permits AI tools in all parts of the project. I used Claude Code (Anthropic) for planning, schema proposals, back-end and front-end code, SQL drafts, tests, documentation, and review passes. I also used it as a reference, in the same way as documentation. I treated each AI output as a proposal, not as proof. I recorded each interaction that changed a decision or an implementation in `docs/ai_evidence/ai-use-record.md`, and five annotated conversations are in `docs/ai_evidence/conversations`.

### 8.2 Accepted, revised, and rejected suggestions

| Decision | Suggestion | Verification and result |
|---|---|---|
| Accepted | A 17-table schema with three junction tables and a separate specifications table | I listed the functional dependencies by hand and confirmed third normal form. The migration created all 17 tables on MySQL 8.4. |
| Revised | The simulator moved every machine to IDLE at the end of a run | The shared state machine rejected WARNING to IDLE in the first run. A machine with an active fault now stays in WARNING. |
| Revised | An ORM expression counted failed inspections | The API gave 1 failure where query 01 gave 52. I read the compiled SQL and replaced the expression with an explicit CASE. |
| Revised | The login throttle counted failures per client address before the password check | A review found that, behind the development proxy, five wrong passwords from any user locked out all users. The throttle now checks the account first and counts the address only after a failure. |
| Rejected | The Alembic autogenerated downgrade | MySQL refused to drop an index that backs a foreign key, and the downgrade stopped halfway. I removed the explicit index drops and tested the downgrade again. |
| Rejected | Demo e-mail addresses on a `.local` domain | The e-mail validator rejected `.local` as a reserved name. I changed the domain to `example.com`. |

**Table 7.** Representative AI suggestions and their verification.

### 8.3 Verification methods

Each AI proposal passed one or more of these checks before I kept it:

1. Run against MySQL 8.4: migrations up and down, seed loads, queries, and API calls.
2. Cover with an automated test.
3. Compare with course concepts: normalization, keys, constraints, and transactions.
4. Read line by line, and rewrite parts with an unclear intent.

The most important lesson is that generated code can look complete and still be wrong. Each problem in Table 7 became visible only when the code ran against the real MySQL server.

## 9. Scope and Schema Change

The most meaningful change after the proposal came from a schema review on 2026-11-03, before the first schema was committed (row 25 of the AI use record). I read each foreign key again and asked one question: what happens to the history if someone deletes this parent? Four foreign keys used CASCADE on history tables. A batch deletion would have removed its units, inspections, material links, and investigation links without a warning.

The review changed the schema in four ways:

| Change | Reason |
|---|---|
| CASCADE changed to RESTRICT on units, inspections, batch_materials, and investigation_batches | History tables now block the delete of their parent. |
| Missing CHECK constraints added, to a total of 14 | Rules such as time order, the quarantine reason, the closed timestamp, and the event state pair were enforced only in the service. The database now enforces them too. |
| Two indexes added | The daily production query and the alert list did full scans. |
| Atomic UPDATE for `quantity_completed` | Two batch completions at the same time could overwrite each other. |

**Table 8.** Changes from the schema review.

The review added 16 regression tests. Today `backend/tests/integration/test_foreign_keys.py` deletes parent rows and confirms each RESTRICT, CASCADE, and SET NULL rule. Later changes also extended the scope. A second migration linked alerts to orders. The proposal described six investigation rules, and I added a seventh rule (R7, CUSUM).

## 10. Limitations, Lessons Learned, and Future Improvements

### 10.1 Limitations

- The simulation models three machines and three products with simple measurement distributions. It gives realistic data for database work, but it does not model real machining physics.
- The investigation thresholds are fixed in code. The API cannot change them per request.
- `material_lots.quantity_received` is never decreased. The system records material use per batch, not as a running balance.
- Timestamps have no time zone. The server reads them as local time.
- The login throttle counts in memory, per API process.
- The front end keeps the JWT in `localStorage`. A cross-site scripting defect could expose the token.
- The application runs locally. No hosted deployment exists.

### 10.2 Lessons learned

- A delete rule is a design decision for each foreign key. It shows which tables are history and which rows belong to a parent.
- EXPLAIN must be checked on the real server. When the whole table is inside the window, MySQL prefers a scan, and the index does nothing.
- MySQL commits each DDL statement immediately. A failed migration can leave a schema half changed, so each migration must go down and up again before it is kept.
- A rule in a CHECK constraint and the same rule in a service are not duplicates. The service gives the user a clear message. The constraint protects the data from all other paths.
- An ORM does not remove the need to know SQL. The ORM can make a statement that looks correct and gives a wrong count.
- When several features are built in parallel, the shared contracts must be written down first, for example the list response format.

### 10.3 Future improvements

1. Release from quarantine with a recorded reason, and the `CONSUMED` lot status.
2. A scheduled run of the overdue-order check.
3. Investigation thresholds that an engineer can change per request.
4. Automatic dependency scans in continuous integration.
5. A hosted deployment with a shared throttle store and token revocation.

## 11. Personal-Work Summary

This is an individual project. I am responsible for all of its parts:

- I defined the problem, the users, the MVP, and the stretch goals, and I kept the MVP boundary fixed.
- I designed and reviewed the 17-table schema and the delete rule of each foreign key. I ran each migration up and down on MySQL 8.4.
- I checked the fourteen SQL files against the demonstration data and recorded their EXPLAIN plans.
- I directed the AI tool, decided which suggestions to accept, revise, or reject, and verified each kept result with a test or a query.
- I rejected the first light dashboard as too generic and approved the control-panel direction that replaced it.
- I wrote and submitted the proposal, the Milestone 1 report, and the Milestone 2 check-in report.
- I kept the AI use record and the five annotated conversations in `docs/ai_evidence`.

## References

1. E. F. Codd, "A Relational Model of Data for Large Shared Data Banks," Communications of the ACM, vol. 13, no. 6, pp. 377 to 387, 1970.
2. Oracle Corporation, MySQL 8.4 Reference Manual. https://dev.mysql.com/doc/refman/8.4/en/
3. Oracle Corporation, MySQL 8.4 Reference Manual: Window Functions. https://dev.mysql.com/doc/refman/8.4/en/window-functions.html
4. Oracle Corporation, MySQL 8.4 Reference Manual: CHECK Constraints. https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html
5. SQLAlchemy Project, SQLAlchemy 2.0 Documentation. https://docs.sqlalchemy.org/en/20/
6. Alembic Project, Alembic Documentation. https://alembic.sqlalchemy.org/
7. FastAPI Project, FastAPI Documentation. https://fastapi.tiangolo.com/
8. E. S. Page, "Continuous Inspection Schemes," Biometrika, vol. 41, no. 1/2, pp. 100 to 115, 1954.
9. D. C. Montgomery, Introduction to Statistical Quality Control, 8th ed. Hoboken, NJ: Wiley, 2019.
10. OWASP Foundation, Authentication Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
11. Microsoft, Playwright Documentation. https://playwright.dev/
12. AeroSpace and Defence Industries Association of Europe, ASD-STE100 Simplified Technical English. https://www.asd-ste100.org/
