# Contributing to Coxy Wallet

Contributions should leave the next developer able to understand, run, test, and maintain the change using the repository alone. AI assistance is optional; authors remain responsible for every submitted line and for explaining its behavior.

**Adoption note:** this guide describes the intended workflow. The setup and command status in [Development](docs/DEVELOPMENT.md) is authoritative until the first tooling change is implemented and verified.

## Your normal workflow

1. **Choose one task.** Explain the problem and the expected result in an issue or a focused pull request. Discuss public interface changes, new dependencies, storage changes, and major refactoring before implementing them. Report security vulnerabilities through [Security](SECURITY.md).
2. **Prepare a local environment.** Follow [Development](docs/DEVELOPMENT.md). Use synthetic fixtures and disposable test services. Never copy production configuration, wallet storage, databases, or logs into a development environment.
3. **Create a branch.** Branch from the documented default branch. Use a descriptive name such as `fix/account-selection` or `docs/setup`. A fork is useful where repository access permits it; it is not required for every contributor.
4. **Make the smallest coherent change.** Preserve current interfaces and storage behavior. Keep unrelated formatting, file deletion, dependency updates, and functional changes separate.
5. **Verify the result.** Run the documented local checks. For a bug, add a regression test that fails for the original defect and passes after the fix. Test affected integration boundaries and failure cases as appropriate.
6. **Open a pull request.** State the problem, the change, its compatibility impact, and the actual checks run. Mark unavailable checks as `NOT RUN` with the reason. Link the issue and include safe recovery notes where state or deployment is affected.
7. **Review and merge.** Address review comments and keep the branch current. Required checks and an independent review must pass before merge. The author does not approve their own change.

## A small change should have a small review

An ordinary bug fix usually needs a clear explanation, a focused regression test, and review of the affected behavior. A documentation correction needs accurate content and working links. It does not need a new formal model or a full test campaign.

Changes to authorization, signing, payment state, recovery, shared interfaces, dependencies, or CI need a reviewer familiar with that boundary. Update the relevant specification or threat-model entry and provide evidence for the affected invariants. See [Engineering](docs/ENGINEERING.md) for examples.

## Code expectations

- Use clear names and small functions with explicit inputs, outputs, and dependencies.
- Explain **why** a constraint, ordering rule, or unusual compatibility choice exists. Do not add comments that simply repeat the code.
- Keep decisions and calculations separate from database, HTTP, clock, and filesystem effects where practical.
- Validate external input at the boundary; establish authorization on the server for the exact user, account, application, and operation.
- Add a dependency only when its benefit exceeds the maintenance and security cost. Review its transitive dependencies, license, support, and installation behavior.
- Emit only documented diagnostic fields. Never dump arguments, objects, configuration, session values, or request bodies.
- Update the relevant contract or diagram when externally visible behavior changes. Do not invent a new documentation file for every trivial edit.

Use the surrounding code style and compatible language features. Improvements to legacy structure should be incremental and protected by tests; a style cleanup must not silently change runtime behavior.

## Test and evidence rules

PHP unit and property tests must call the real PHP functions under test. JavaScript tests must exercise the actual JavaScript module. Models, mocks, coverage percentages, and manual screenshots each answer limited questions; none substitutes for all other evidence.

Keep normal tests deterministic and offline where possible. Use a disposable database for SQL, transaction, persistence, and race-condition checks. Enabled chain adapters need separate test-network acceptance. Administration needs independent acceptance. DEX remains excluded.

Use only synthetic test data. Do not submit credentials, wallet secrets, production records, raw diagnostic exports, or user-identifying traces in commits, issues, screenshots, or CI artifacts.

## Commit and collaboration habits

Before committing, inspect the diff and stage the intended files explicitly. Use a message that explains the change. Commit dependency lockfiles when the dependency graph changes; do not run a general dependency update merely to install a checkout.

Keep review discussion factual and considerate. Follow the [Code of conduct](CODE_OF_CONDUCT.md). Ownership and escalation are described in [Maintainers](MAINTAINERS.md) and [Governance](GOVERNANCE.md).
