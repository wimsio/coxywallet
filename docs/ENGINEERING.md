# Engineering guide

This is the proposed engineering standard for Coxy Wallet. Tool integration, test coverage and implementation evidence must be verified in the repository before being described as complete. DEX is outside this work.

For an ordinary change, understand the relevant function, preserve its contract, add a useful regression test and request review. Use the deeper techniques below when the change touches authorization, signing, payment state, concurrency or another trust boundary. Setup belongs in [DEVELOPMENT.md](DEVELOPMENT.md); release checks belong in [CI_CD.md](CI_CD.md).

## 1. Make intent visible

Use names and short functions that explain the operation. Add comments where a reader needs the reason, an invariant, a compatibility constraint or an explanation of surprising behavior. Describe units, accepted types, side effects, failure results and caller responsibilities at public boundaries. Link unusual security decisions to a specification or issue.

Avoid comments that repeat the statement. Update comments in the same change as the behavior. Do not claim that a function validates ownership if it expects the caller to do that.

Illustrative PHP comment, with the surrounding implementation omitted:

```php
// Keep the selected account fixed through review and approval. Reading the
// current UI selection here could authorize a different account after a switch.
$operationAccount = $reviewedIntent->accountId();
```

This is a documentation example, not an assertion that this class exists.

## 2. Write a small specification beside each module

A short module README is sufficient initially. Describe current behavior separately from a proposed change. Include a diagram only when it clarifies branching, state or dependencies.

| Field | What to record |
| --- | --- |
| Purpose and entry points | Responsibility, callable functions/routes and callers. |
| Contract | Inputs, units, validation, outputs, errors and compatibility. |
| State and effects | Storage owned, external calls, transactions and lifecycle. |
| Security | Trusted inputs, authorization scope, invariants and failure behavior. |
| Dependencies | Required interfaces, optional features and disabled behavior. |
| Verification | Relevant tests, assumptions, known gaps and reproducer. |

Keep examples synthetic. Record an architectural decision briefly when changing a contract: problem, chosen approach, alternatives and migration consequences. A routine correction does not require a separate design document.

## 3. Keep modules replaceable and dependencies explicit

Give each module a clear responsibility. Call its public interface rather than reaching into its database tables or internal files. Pass dependencies into functions or constructors where practical. Use a small interface for an external provider, clock or persistence operation when doing so enables a real substitution or test.

The following is a conceptual dependency pattern. Map it onto existing folders incrementally.

```mermaid
flowchart TD
    A["Route or user interface"] --> B["Use case"]
    B --> C["Pure rules"]
    B --> D["Service contracts"]
    E["Database and provider adapters"] -. "implement" .-> D
```

Keep shared code small and specific. Avoid a general helper collection that gives every feature access to every other feature. Introduce an abstraction when it removes a concrete dependency, rather than wrapping every function automatically.

A feature can be disabled only when callers receive a defined result and unrelated features retain their behavior. Test disabled, unavailable and reconnecting states. Before removing a folder, verify runtime includes, routes, dynamically selected adapters, scheduled work and stored operation references. File names alone do not establish whether a module is unused.

## 4. Prefer pure rules with explicit effects

Where practical, business decisions should return the same result for the same inputs and leave their inputs unchanged. Pass in time and other changing context. Keep database writes, network requests, session changes and logging at deliberate boundaries.

This functional style works alongside PHP classes and existing JavaScript. It does not require a new language or a rewrite. Use immutable operation context to preserve the reviewed account, recipient, amount, asset and network. Persist changes through explicit transitions with defined transaction boundaries.

Characterize existing numeric and type-conversion behavior before tightening it. Financial amounts require documented units, bounds and exact arithmetic; a refactor must preserve the existing supported representation until a separate migration is reviewed.

## 5. Test the implementation developers actually ship

Use PHPUnit for PHP behavior and the Node test runner for suitable JavaScript units. Select a maintained PHPUnit version compatible with the declared PHP runtime. These tools are proposed choices until integrated and verified. Their official [PHPUnit documentation](https://phpunit.de/documentation.html) and [Node documentation](https://nodejs.org/api/test.html) describe their supported interfaces.

| Test level | Useful evidence |
| --- | --- |
| Unit | A real function or class handles normal, boundary and rejected inputs. |
| Integration | Real components work together, including database constraints and transactions. |
| Browser or acceptance | A supported user journey still works across the public and private wallet. |

For a bug, add a failing reproducer before its fix where feasible. Assert externally meaningful results and state. A test that merely repeats the implementation's calculation provides weak evidence.

Use disposable fixtures and an isolated database matching the supported database family. Authorization and idempotency tests must exercise actual persistence; test doubles alone cannot verify locking or competing requests. Test timeouts and interrupted operations without broadcasting real payments. Keep live provider checks separate and explicitly enabled.

Report passed, failed and not-run checks separately. Coverage helps locate untested branches; it does not establish correctness. Apply additional review and tests to critical branches. Do not make arbitrary coverage targets appear to be achieved evidence.

## 6. Add property-based tests where many cases matter

Write the invariant first, then generate meaningful inputs and call the production implementation. Useful wallet properties include:

- Disconnecting one application's grant preserves another application's authorization.
- Changing the selected UI account cannot change an already reviewed operation.
- Duplicate callbacks and retries cannot create a second fulfillment.
- Normalization preserves its documented meaning across ordering and duplicate inputs.
- Invalid or oversized inputs cannot create persistent financial state.

Cover valid and invalid cases deliberately, including empty inputs and boundaries. Record the generator's reproducible random seed and case count; this is test metadata, never a wallet recovery secret. Reduce a failing case to the smallest useful example using shrinking where available, then retain that example as a regression test.

Generated PHP checks must retain PHP's actual coercion and error behavior. A model written in another language cannot establish those semantics. A small generated-test helper can be enough; add a specialist package only after reviewing its benefit and dependencies. Use any Jimba property-testing API only after verifying the exact vendored version and its behavior.

## 7. Diagnose failures without exposing data

Use the smallest tool that answers the question. Start with a reproducer, the failing assertion, the module contract and the relevant call path. Introduce one compatible static-analysis tool if it helps detect type or control-flow errors. Baseline existing issues explicitly and prevent newly introduced issues from being hidden by that baseline.

PHP's [Reflection API](https://www.php.net/manual/en/book.reflection.php) can inspect class and function metadata. In isolated tests, inspect signatures, visibility and interface conformance. Avoid reading object values, constants or default values that may contain sensitive data. Load only reviewed test subjects; loading a production bootstrap can itself cause effects. Reflection does not establish correct behavior or reveal every hidden defect.

Use a step debugger or profiler locally with synthetic fixtures when execution order, allocation or timing matters. Disable remote debug listeners in deployed environments. Browser network inspection must use disposable sessions; never attach raw request exports or storage dumps to issues.

## 8. Keep logging narrow and replaceable

Expose a small logging adapter with documented event names and allowed fields. MyLogPHP is a candidate server-side implementation and Jimba a candidate browser implementation; verify provenance, compatibility, maintenance and failure behavior before integration. Application rules should not depend on a particular logger.

Prefer an event code, stage, outcome, elapsed time and an approved non-sensitive correlation reference. Bound event size and rate. Sanitize permitted text, restrict access and define retention. Test the logging sink being unavailable. Diagnostic failures must not change a business result or cause a payment callback to run twice. Durable payment journals remain separate business state and need their own failure rules.

Verbose debugging is disabled in production. Keep required operational events deliberate and minimal; a debug flag must not enable a public inspection endpoint or weaken authorization. Tests must check the allowed output fields as well as the logger's failure behavior.

Never collect passwords, PINs, recovery phrases, private keys, database credentials, session or access tokens, raw request bodies, wallet contents or arbitrary exception dumps. Redaction after collection is too late. Diagnostic tools receive only approved fields. The [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) provides further guidance on exclusions, protection and failure testing.

## 9. Use formal methods for specific difficult properties

Start with a precise state machine and invariants. Authorization revocation, duplicate callbacks and interrupted submissions are good candidates for a small model because ordering and concurrency matter.

For each model, record the implementation revision, state mapping, assumptions, explored bounds, tool version, properties and result. Make transaction atomicity, network failure and fairness assumptions explicit. Check safety, such as preventing a second fulfillment, and relevant liveness, such as reaching a resolved state when required services recover.

Tools such as TLA+ can explore specifications above implementation level; see [Lamport's overview](https://lamport.azurewebsites.net/tla/high-level-view.html). A checked finite model is evidence about that model under its assumptions. Connect counterexamples and intended transitions to executable integration tests. A formal proof needs its own stated theorem and assumptions. Neither a model result nor a tool can certify the absence of every backdoor across the complete wallet, dependencies and deployment.

## 10. Control dependencies and preserve reproducibility

Before adding a dependency, explain the need, existing alternatives, direct and transitive cost, maintenance status, license, provenance and removal path. Keep runtime dependencies separate from development tools. Dependency minimization does not justify implementing custom cryptography.

For Composer-managed application dependencies, commit the lockfile and install from it. Review dependency updates in focused pull requests. Composer documents how [locked installs preserve selected versions](https://getcomposer.org/doc/01-basic-usage.md). Check advisories and unexpected dependency changes; a clean advisory scan is one input to review.

Add an npm lockfile and `npm ci` only when npm dependencies actually exist. For vendored assets, record upstream source, version or revision, integrity digest, license and local changes. Pin downloaded build tools and workflow actions to reviewed versions or immutable references, and retain a deliberate update process.

Keep one authoritative dependency graph for each managed ecosystem. Do not install the same library through both a package manager and an unrelated copied bundle without an explicit reason. Investigate incompatible constraints and duplicated versions instead of bypassing platform checks or accepting a broad update. Review autoloading and browser module resolution when dependencies change. Remove a dependency only after proving that its code and transitive consumers are unused.

Maintain one documented development profile shared with CI: PHP, extensions, Composer, Node where needed and the disposable database. Keep configuration values and operational records outside source control. See [DEVELOPMENT.md](DEVELOPMENT.md) for setup and [CI_CD.md](CI_CD.md) for controlled releases.

**TODO(project):** Confirm the tool versions, module owners, event catalogue and required checks during adoption. Record implementation status alongside evidence rather than treating this guide as proof of compliance.
