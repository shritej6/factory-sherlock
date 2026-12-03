# Milestone 2 Check-in

Shritej Gunda, CS3320 Database Systems, Factory Sherlock, 2026-11-20

**Outcome of the instructor check-in**

- I showed the project to the instructor in class. The application ran on my laptop with MySQL 8.4, the API, and the web interface.
- I explained the problem. A machine shop has three CNC machines. The defect rate on one machine goes up. The engineer must find what changed, where, and when.
- I explained the database. The schema has 17 tables, three junction tables, 14 CHECK constraints, and an index on every foreign key. Alembic migrations hold the schema. Each table is in third normal form.
- I explained the simulator. It writes one day of production into the database. A fixed seed gives the same data on each run. Machine CNC-03 gets tool wear in the demo.
- I explained the investigation engine. Seven rules run SQL queries. Each evidence card shows the SQL text and the rows it returned. The summary does not claim a cause.
- I explained traceability, the fourteen analytical queries, the four roles, the login throttle, and the tests. Five GitHub Actions workflows passed on 2026-11-08.

**Next milestone: final presentation and submission**

- Correct four statements in README.md: the record count, the milestone list, the Node.js version, and the CI time zone.
- Replace every bracketed prompt in the Week 12, 13, and 14 reports with my own words.
- Merge the feature branch into main, push, and tag v1.0.0-rc1.
- Record the narration for videos 2 to 6 and make the slides for video 1.
- Rebuild the report PDFs, check the page counts, and upload the final report to Canvas before the defense.
- Prepare the live demo: reset the demo data, open an investigation on CNC-03, show the control chart and the 429 error path.

**Challenges faced**

- Interface redesign. I replaced the sidebar layout with a black control-panel layout late in the project. Every page changed. All screenshots and videos had to be captured again.
- Two active branches. A merge on 2026-11-08 had a conflict in the Week 13 report and two generated documents. I resolved it by hand and rebuilt the documents.
- Stale documentation. A number check found four statements in README.md that did not match the repository. The fixes are in the next milestone.
- Time. The narration, the slides, and the personal reflections need my own voice and words. They are not done yet.
