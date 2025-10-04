# Docker Definition

Since our automatic tests must validate both SQL and MongoDB, using SQLite alone is not sufficient to cover MongoDB behavior. To ensure proper coverage, we will use Docker containers to run automated tests for both SQLite (representing SQL databases) and MongoDB side by side.

Got it. Here is a clear, text-first CI/CD definition for LPB that you can drop into your Wiki. It focuses on intent, rules, and flow rather than code.

# CI/CD Definition

## Goals

* Keep the main branch always green, deployable, and standards-compliant.
* Validate contributions across SQL and MongoDB storage.
* Require tests, static analysis, and documentation artifacts before merge.
* Produce traceable releases with quick rollback.

## Branching Model

* Main: protected, always green.
* Feature branches: `feat/*`, `fix/*`, `chore/*`, `docs/*`.
* Release tags: `vMAJOR.MINOR.PATCH` created from main.

## Triggers

* Pull Request to main: run full CI.
* Push to main: run CI and publish artifacts.
* Tag push `v*`: run release workflow.

## Required Checks on Pull Requests

All must pass before merge:

1. Static analysis: PHPStan at the level defined in the repo.
2. Style check: code style linter or fixer in check mode.
3. Unit and integration tests in a matrix:
   * SQL driver: SQLite or Postgres depending on the suite.
   * Mongo driver: MongoDB 7 service.
4. Database compatibility:
   * Migrations run clean for SQL and Mongo in isolation.
   * Seeds or factories build minimal fixtures where required.
5. Security and dependency health:
   * `composer audit` or equivalent advisory check.
6. Coverage threshold:
   * Global line or branches coverage target agreed by the team.
7. Documentation artifacts attached to the PR:
   * ERD or architecture diagram for data changes.
   * Brief concept on SQL and document DB consistency and read/write paths.
   * Change log entry draft and upgrade notes if needed.

## Test Strategy

* Test pyramid:
  * Fast unit tests first, no I/O.
  * Integration tests for repositories, events, queues, and HTTP.
  * Minimal end-to-end smoke on critical flows.
* Dual storage validation:
  * SQL suite uses SQLite in memory for speed or Postgres service if a feature needs real SQL semantics.
  * Mongo suite uses a MongoDB container service.
* Environment isolation:
  * Distinct `phpunit.xml` or Pest profiles per driver.
  * `.env.testing.sql` and `.env.testing.mongo` with explicit drivers and connections.
* Data lifecycle:
  * Run migrations up and down cleanly.
  * Use transactional tests where supported.
  * For Mongo, clear affected collections before each test group.

## Caching and Artifacts
* Cache Composer dependencies keyed by `composer.lock`.
* Cache PHPStan results if enabled.
* Publish artifacts on success:
  * Test reports and coverage reports.
  * ERD and diagrams uploaded from PR attachments to the run artifacts.
  * SBOM or lockfile snapshot for traceability.

## Quality Gates

A PR is eligible to merge only if:

* All checks pass.
* At least one maintainer approves after reviewing:
  * Code structure, DDD boundaries, naming, and performance impact.
  * Tests quality and coverage relevance.
  * The ERD and consistency concept for dual storage.
  * Docs update in the repo where applicable.

## Merge Rules

* Squash merge into main with a clean, conventional commit title.
* Delete source branch after merge, unless flagged for follow-up.

## Release and Versioning

* On tag `v*`:
  * Re-run tests and analysis.
  * Build and attach release artifacts, including change log for that version.
  * Publish release notes summarizing changes, migration steps, and any flags for storage behavior.

## Rollback

* If a bad release is detected:
  * Revert merge commit in main or redeploy the previous tag.
  * Open a follow-up issue with a postmortem checklist:

    * Failing scenario
    * Missing test cases
    * Prevention steps to add to CI gates

## Secrets and Configuration

* Store secrets in GitHub Environments, scoped to release jobs only.
* CI jobs for PRs run with minimal permissions and no production secrets.
* Enforce principle of least privilege for tokens.

## Observability

* Export JUnit and coverage to job summaries for quick triage.
* Fail fast on static analysis or audit to save compute time.
* Keep logs for DB containers to help diagnose environment-specific failures.

## Contributor Checklist Summary

* TDD used and tests included.
* Storage matrix respected: SQL and Mongo validated.
* ERD or diagram attached.
* Concept note on SQL and document DB coexistence attached.
* Documentation updated: change log, upgrade notes, README or Wiki as needed.

# Core of the Project

At its heart, this project is built on **Domain-Driven Design (DDD)** principles, where the domain defines the rules and the code is shaped around them. The **core domain** is defined by two central concerns:

1. **Dual Database Architecture**
   The system is designed to work seamlessly across **SQL** and **document-oriented databases (MongoDB)**. This duality is not an afterthought; it is central to the project’s mission. Every model, repository, and abstraction in the core respects this requirement, ensuring that developers can build features without being locked into a single storage engine.

2. **Data Validation and Integrity**
   All data that enters or leaves the core must pass through a strict validation layer. This guarantees not only correctness but also consistency across different storage backends. By embedding validation rules at the domain level, we ensure that the business logic remains resilient and predictable, regardless of the database technology in use.

3. **Security as a First-Class Citizen**
   Security is baked into the architecture, not patched on top. The core introduces a **protective security layer** designed to:

   * Prevent malicious scripts or injections.
   * Sanitize and validate inputs before they ever reach persistence.
   * Guarantee that unsafe operations cannot “reach the surface,” preserving the trust and integrity of the entire project.

4. **Extensibility and Isolation**
   Following DDD, the core domain is **isolated** from external concerns (frameworks, UI, infrastructure). This separation makes it easier to extend the system, replace components, or integrate new technologies without compromising the stability of the project.

5. **Resilience Through Testing**
   Every domain concept is backed by **Test-Driven Development (TDD)**. Tests not only validate business rules but also ensure that dual database behavior remains consistent and secure.