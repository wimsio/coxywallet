# Development

The goal is a predictable local workflow: obtain the source, install its locked development tools, run checks, make a focused change, and reproduce failures without access to production systems.

**Setup status: specification awaiting implementation and project details.** This documentation pack contains no Composer scripts, test-runner configuration, environment image, or CI workflow. The commands below define the interface the first tooling change should implement. They must be tested on a clean checkout before being advertised as a working quick start.

## 1. Complete the environment record once

Keep this record as the single source of truth for local and CI compatibility. Choose runtime versions from the supported deployment profile; do not upgrade the live PHP runtime merely to use a newer test runner.

| Item | Project value to fill in |
| --- | --- |
| Canonical repository, default branch, and starting revision | TODO(project): URL, branch, and exact baseline commit or tag |
| PHP runtime and extensions | TODO(project): supported runtime profiles and required extensions; choose a compatible PHPUnit version |
| Composer and Node.js | TODO(project): verified development versions; record the Node version used by JavaScript tests |
| Database | TODO(project): engine, version, schema setup/reset command, SQL mode, character set, and relevant isolation assumptions; no connection values |
| Local web entry point | TODO(project): exact start command, localhost URL, public document root, and private source mapping |
| Test fixtures and services | TODO(project): synthetic fixture command, offline providers, disposable database lifecycle, and any separately enabled test-network checks |
| Platform settings | TODO(project): supported operating systems, timezone, locale, and any relevant integer-width or filesystem assumptions |
| Configuration contract | TODO(project): names and meaning of required settings, locally generated test setup procedure, and which role supplies private values outside the repository |
| Verified setup evidence | TODO(project): date, clean-checkout revision, tested platforms, and actual command results |

Record version pins in the appropriate tool manifests as well as explaining compatibility here. A lockfile fixes dependency versions; it does not by itself fix the PHP runtime, extensions, database behavior, locale, or external services.

## 2. Obtain and run the project

1. Install Git and the documented PHP, Composer, and Node versions using their supported installation instructions.
2. Clone the approved repository and check out the documented baseline. Inspect repository-owned installation scripts and dependency/plugin permissions before running unfamiliar code.
3. Install the committed dependency graph. For an application with Composer configured, use `composer install`, not a routine `composer update`. If npm dependencies are actually used and a lockfile is committed, use `npm ci`; a vendored JavaScript test helper alone does not require npm dependencies.
4. Follow the completed local configuration contract and initialize a **disposable** database with synthetic fixtures. Private values are handled locally by authorized people and never copied into documentation, tickets, or chat.
5. Run the implemented fast checks. Start the application using the completed local web entry-point instruction and exercise the feature you are changing.

The serving document root must expose only the intended public application. Do not serve the repository root or expose private source, tests, development tools, configuration, or logs. Do not import a live database or existing wallet storage to make local setup work.

## 3. Keep a small command interface

**Proposed interface — not implemented by this pack:**

| Command | Intended behavior |
| --- | --- |
| `composer install` | Install the committed PHP dependency versions once the manifest and lockfile exist |
| `composer test` | Run PHP unit/property tests and the JavaScript fast suite |
| `composer check` | Run the fast suite, syntax validation, and the chosen static checks; fail on an unavailable required tool |
| `composer test:integration` | Run the disposable-service integration suite with documented setup and cleanup |
| `composer build` | Produce approved release artifacts and a manifest from the selected revision; this is a maintainer task |

The ordinary contribution loop should need only `composer check` plus any integration check relevant to the change. The same command must have the same meaning locally and in CI. Browser and chain acceptance may remain separate, explicitly documented tasks with their own prerequisites.

Use PHPUnit for PHP code and the Node test runner for JavaScript modules. The verified Jimba implementation can support JavaScript diagnostics and generated tests through an adapter. Select PHP property-testing support after checking compatibility and maintenance; do not add multiple overlapping frameworks. An established local debugger or editor is optional. Containers may be offered as a convenience later, while preserving a documented native path.

## 4. Write down the accepted behavior

The table below comes from the project owner's reported working baseline. It is a **regression checklist**, not evidence that this pack ran or automated the checks. Each release must record its own revision, environment, result, and limitations.

| Area | Behavior to preserve |
| --- | --- |
| Authentication and wallet access | Existing sign-in/unlock; test-account enrolment; supported import/recovery; existing wallet storage compatibility |
| Accounts | Account 0 and at least two additional accounts retain the correct address, balances, tokens, history, and transaction context |
| dApp connections | MORF and Contest connect, reject, disconnect, and reconnect; disconnecting one preserves unrelated connections |
| Navigation | Send to Receive before transaction start; Tokens stays a token list; read-only navigation creates no false pending-operation block |
| Native payments | ADA and native-token review, approval, recipient, amount, pending state, and reconciliation; other adapters only when enabled |
| Merchant checkout | One fulfillment after independent recipient, amount, transaction-validity, and confirmation checks |
| MORF credits | Invoice, approved burn, verified claim, and entitlement once despite duplicate callbacks or retries |
| Administration | New/Resume, history, inspection, search, reconciliation, and safe cancellation; **separate acceptance still required** |
| Existing interface | Wallet Pro, Explorer, Prices, Transactions, themes, mobile navigation, help, and PDF access |

DEX is excluded. Do not include unrelated Contest or MORF implementation changes in a Wallet cleanup. Test the integration contract with the corresponding accepted application version.

If characterization reveals unsafe behavior, record it as a defect and specify the desired invariant. Do not turn an unsafe result into a permanent acceptance requirement or weaken a failing security assertion to obtain a green build.

## 5. Troubleshoot reproducibly

Reproduce a failure on the same revision and documented runtime. Narrow it to the smallest function, request contract, or state transition using synthetic inputs. Capture the test name, expected and actual safe result, error code, and minimal failing input. For a property test, record the non-secret random-generator seed and the reduced counterexample.

Use the diagnostic procedure in [Engineering](ENGINEERING.md). Avoid full logs, argument dumps, browser storage exports, database exports, and configuration output. A report should be understandable from its safe reproduction without access to a developer's machine.

For a flaky test, track the cause and owner; do not silently retry until it passes. An infrastructure outage or missing tool is an unavailable check, not a successful application test. Mark it clearly and keep required checks blocking until they can run.

## Maintainer adoption checklist

- Complete the environment record and the contacts/support/license entries in the root documents.
- Add the small PHP/JavaScript tool setup in a separate reviewed change; commit compatible manifests and lockfiles.
- Verify installation, one real PHP test, one real JavaScript test, and `composer check` from a clean checkout with no production access.
- Add the single CI workflow described in [CI and delivery](CI_CD.md), then configure required checks and review settings.
- Add integration coverage and release packaging in bounded follow-up changes. Record any remaining checks as planned, not passed.
- Replace the setup-status note only after the instructions are genuinely reproducible. Keep the deeper engineering and threat references available on demand.

## References

- [Composer basic usage and lockfiles](https://getcomposer.org/doc/01-basic-usage.md)
- [Composer scripts](https://getcomposer.org/doc/articles/scripts.md)
- [PHPUnit supported versions](https://phpunit.de/supported-versions.html)
- [Node.js test runner](https://nodejs.org/api/test.html)
