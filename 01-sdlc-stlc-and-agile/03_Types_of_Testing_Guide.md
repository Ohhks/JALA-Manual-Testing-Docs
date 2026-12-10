# Item 21: Types of Software Testing (Interview Guide)

## a) Re-testing vs Regression Testing
- **Re-testing:** Re-running the **exact failed test case** after a developer fixes a defect, to verify that specific bug is resolved.
- **Regression Testing:** Re-running **existing passing test cases** across related modules to ensure the bug fix or new feature did **not break** anything that already worked.

## b) Performance Testing
- Evaluates speed, responsiveness, stability, and scalability under load (e.g., **Load Testing** with expected concurrent users, **Stress Testing** beyond capacity, **Spike Testing** for sudden traffic bursts). Tools: JMeter, k6.

## c) Smoke Testing vs Sanity Testing
- **Smoke Testing ("Build Verification"):** Shallow, wide check on a brand-new build to confirm core critical flows work (e.g., *Does Magnus load? Can Admin log in? Does Employee Search open?*) before investing time in full testing.
- **Sanity Testing:** Narrow, deep check after a small bug fix or minor change to confirm that specific area and its immediate behavior work properly before full regression.

## d) Ad-hoc Testing vs Exploratory Testing
- **Ad-hoc Testing:** Informal, unplanned testing without formal test cases, relying on intuition to try breaking the app quickly.
- **Exploratory Testing:** Simultaneous learning, test design, and test execution — structured around a **charter/timebox** (e.g., *"Explore Employee Create form validations for 30 minutes and note edge cases"*).

## e) Functional, Integration, System & UAT Testing
- **Functional Testing:** Verifies each feature works against business requirements (login, search, create, edit, delete).
- **Integration Testing:** Verifies data flows properly **between modules** (e.g., creating an employee on `/Employee/Create` appears accurately in `/Employee/Search` and database).
- **System Testing:** End-to-end testing of the **complete, integrated application** as a whole against the SRS/FSD.
- **UAT (User Acceptance Testing):** Final validation performed by real business users / clients in a staging environment to confirm the software is ready for live production launch.

## f) Black Box Testing vs White Box Testing
- **Black Box Testing:** Testing functionality from the user's perspective **without looking at internal source code** (techniques: Equivalence Partitioning, Boundary Value Analysis, Decision Tables, State Transition).
- **White Box Testing:** Testing internal code structure, branches, loops, and conditions **with full visibility into the source code** (typically done by developers via unit tests).
