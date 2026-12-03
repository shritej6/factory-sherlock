# Conversation 4: ORM aggregation that disagreed with raw SQL

Project area: backend services and SQL. Tool: Claude Code. Date: 2026-11-03.
Outcome: revised; reinforces why the ORM does not replace SQL understanding.

## Sequence

1. AI-generated code in quality_service.quality_summary used `func.sum(Inspection.result == InspectionResult.FAIL)` to count failures.
2. Student check: the API smoke test compared `/quality/summary` with the raw query 01 (machine_defect_rate_comparison). The summary reported 1 failure; the SQL file reported 52.
3. Diagnosis: the compiled statement was printed with the MySQL dialect. SQLAlchemy rendered the comparison with a bound parameter in a way that did not aggregate as intended through the ORM session, while the hand-written SQL file used `SUM(i.result = 'FAIL')` directly.
4. Decision: the ORM expression was replaced by an explicit `SUM(CASE WHEN result = 'FAIL' THEN 1 ELSE 0 END)` built with `sqlalchemy.case`, which is portable and easy to read in the generated SQL.

## Verification

- After the change the summary and query 01 agreed (52 failures of 1400 inspections on the first demo run).
- backend/tests/api/test_quality_api.py asserts the summary for a known batch, and backend/tests/integration/test_queries.py asserts that the sum of per-machine failures equals the simulation's reported failures.

## Student annotation

I compiled the ORM statement with the MySQL dialect and read the SQL text. Then I compared the API result with query 01 on the same data. Query 01 gave 52 failures. The ORM code gave 1 failure. I replaced the expression with an explicit CASE expression, and the two results now agree.

I use this example when the rubric asks why an ORM does not remove the need to know SQL. The ORM made a statement that looked correct but gave a wrong count. I found the error only because I compared it with a SQL query that I could read and check.
