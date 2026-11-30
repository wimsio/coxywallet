# Simple CI and release delivery

**Status: implementation plan.** This documentation pack does not install a workflow, Composer scripts, test suites or deployment automation. Adopt the commands only after they exist and pass in a clean checkout. **TODO(project):** Complete exact PHP, Composer, Node and database versions in [DEVELOPMENT.md](DEVELOPMENT.md).

## 1. One routine workflow

Start with one GitHub Actions file, proposed as `.github/workflows/wallet.yml`, running on pull requests and changes to the default branch. A developer runs the same checks locally. PHP tests execute actual PHP code; JavaScript tests execute actual JavaScript code. Python and AI are not prerequisites for this workflow.

Use the command contract in [Development](DEVELOPMENT.md). The routine job installs locked dependencies and runs `composer check`; the integration job runs `composer test:integration`; release preparation uses `composer build`. These project scripts still need implementation and are not built-in Composer features. Use `npm ci` only if the project actually adopts npm dependencies and commits their lockfile. A vendored JavaScript diagnostic library does not by itself require npm.

Keep CI easy to read: environment setup, dependency installation, checks, integration tests, then packaging where appropriate. Test authentication, persistence, retries and concurrent state changes against the real database engine used by the supported profile. Mock-only tests cannot establish database uniqueness or transaction behavior. Browser and chain acceptance checks should cover the affected enabled features; DEX is excluded.

A missing required runtime or skipped required test must fail the relevant gate. Report optional checks separately with an explicit reason. Begin with the supported production profile; add a second runtime profile when the project promises compatibility with it.

## 2. Reproducible inputs and controlled dependencies

Commit application dependency lockfiles. Install from them in CI; dependency updates belong in reviewed pull requests. Record exact runtime and extension versions and database settings needed to reproduce a failure. Composer documents that `install` uses the exact versions in an existing `composer.lock` [1].

Review package additions, transitive changes, Composer plugins and install scripts before trusting them. Keep development tools out of production packages. Review security advisories and define an owner and deadline for unresolved findings; an audit command alone is not a supply-chain review.

Pin approved action revisions using verified full commit hashes, or the repository's supported dependency-lock mechanism after validating it. Record what is pinned and update it deliberately. Never paste an invented hash into a workflow. GitHub's security guidance covers least privilege, dependency control and untrusted workflow inputs [2].

## 3. Protect checks and review

Give pull-request jobs only necessary permissions, normally `contents: read`, and no production credentials or deployment access. Treat fork code and workflow artifacts as untrusted. Do not run untrusted pull-request code through privileged `pull_request_target` or equivalent privileged follow-up jobs. Keep caches and artifact consumers within the same trust policy [2, 3].

Require the configured checks and an independent review before merging. Include workflow and dependency changes in review. Restrict protection bypasses and release/tag creation; use the documented emergency process when needed. Branch-protection availability depends on repository visibility and the GitHub plan [4]. **TODO(project):** Configure the actual required check names and responsible reviewers; writing this policy does not enable those settings.

## 4. Delivery suited to cPanel

Initially, CD means producing a tested release for a maintainer to deploy. Build tools run on developer machines and CI; the cPanel host does not need SSH, Composer, Node or Python.

```mermaid
flowchart TD
    P["Focused pull request"] --> T["Required checks"]
    T --> Q{"Checks and review accepted?"}
    Q -->|No| P
    Q -->|Yes| B["Package approved revision"]
    B --> S["Test packages on staging"]
    S --> R{"Acceptance confirmed?"}
    R -->|No| P
    R -->|Yes| L["Promote the same packages"]
```

The builder should produce separate public and private-code ZIPs with a version, source revision, file inventory and artifact hashes. Package from an explicit allowlist. Include required runtime dependencies; exclude development dependencies, tests, local configuration, runtime records and diagnostic output. Place private code outside the web root according to the verified hosting layout.

Use staging with synthetic data to check installation, affected regressions, navigation, authentication and pending-operation recovery. Record the public/private version combination and results. Promote those same checked artifacts; rebuilding after acceptance produces a different artifact that needs verification. Hashes identify bytes but do not themselves prove a build is safe or reproducible.

Deployment must preserve host-managed configuration and durable journals. Avoid destructive folder synchronization. Verify upload integrity and prevent users encountering a partially activated release; **TODO(project):** document the hosting-specific activation method, deployment owner and maintenance procedure.

## 5. Recovery and release evidence

Before deployment, retain the preceding code packages and confirm their compatibility with current persisted state. Document migration and rollback limits; restoring code cannot undo a submitted transaction, consumed callback or incompatible data migration. Pause and reconcile uncertain operations instead of automatically retrying a payment during recovery.

Record the approved commit, version tag, artifact hashes, dependency versions, check results, acceptance result and deployment decision. Update [CHANGELOG.md](../CHANGELOG.md). Never overwrite an existing released tag with different code.

Automated live deployment can be considered after staging, activation, authorization and recovery are demonstrably reliable. It is not required to start professional CI and continuous delivery.

## References

1. [Composer basic usage and lockfiles](https://getcomposer.org/doc/01-basic-usage.md).
2. [GitHub Actions secure use](https://docs.github.com/en/actions/reference/security/secure-use).
3. [Securely using pull_request_target](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target).
4. [Protected branches and availability](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).
