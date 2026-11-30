# Wallet threat model

**Status: starter model; controls and evidence must be verified against the chosen release.** This document records what we need to protect and how we will check it. It is not an audit certificate or a statement that every control already exists.

**TODO(project):** Name the owner and reviewer; identify the repository revision, deployment profile, enabled adapters and next review date. Replace conceptual components with actual module paths when each area is documented. DEX is outside this scope. Contest and MORF are external systems here; their internal implementations need their own models.

## 1. Scope and assumptions

Review the public Wallet interface, private application code, authentication, account selection, dApp permissions, transaction handling, persistence, administration and release process. Include external calls and callbacks that cross these boundaries.

Confirm where signing occurs, how account ownership is established, which browser origins can communicate, which server routes are public, and which administrative capabilities exist. The names “public” and “private” alone do not establish a security boundary. Record the actual hosting paths, access rules and process permissions without recording their secret values.

Browser extensions, third-party applications, chain providers and package suppliers are independent trust domains. Their responses can be malformed, delayed, duplicated or compromised. A successful provider response is evidence to validate, not authority to bypass a business rule. Host and device compromise remain explicit risks; document the resulting exposure instead of assuming application checks can prevent every consequence.

## 2. Assets, actors and entry points

| Area | What needs protection |
| --- | --- |
| Identity and authority | User ownership, account context, session lifetime, application grants, approval intent and revocation |
| Wallet operations | Correct network, asset, recipient and amount; signing authority; durable pending state and recovery |
| Business records | Invoices, claims, entitlements, payment evidence and administrative decisions |
| Private information | Credentials and key material, personal data, configuration values and sensitive diagnostics |
| Software integrity | Reviewed source, dependencies, build inputs, release artifacts and deployment permissions |

Consider unauthenticated callers, authenticated users attempting cross-account access, malicious dApps, compromised dependencies or providers, and compromised contributor or administrator accounts. Include accidents such as double-clicks, stale tabs, retries, interrupted deployments and clock differences.

Entry points include forms and APIs, browser messages and embedded pages, import/recovery input, callbacks, scheduled reconciliation, administrative tools and the CI/release pipeline. Inventory only interfaces actually enabled in the selected release.

## 3. Logical trust boundaries

The following is a discussion diagram, not a verified runtime map. Add actual origins, endpoints and data classifications during implementation. Arrows show interaction, not permission.

```mermaid
flowchart TD
    U["User browser"] --> P["Public Wallet interface"]
    D["External dApp"] --> P
    P --> A["Private application boundary"]
    A --> S["Persistent operation records"]
    A --> C["External chain or service"]
    C --> A
    M["Administrator"] --> A
```

For every crossing, identify the authenticated actor, permitted operation, validation rules, replay behavior and failure response. Browser-side checks improve usability; the authoritative boundary must independently enforce its rules. Separate UI navigation from approval or submission state.

Use least privilege and explicit trust assumptions. Reject a protected action when its authorization cannot be established. Treat an uncertain external transaction outcome as unresolved state requiring reconciliation, rather than permission to submit a fresh payment. Protect each boundary independently so a UI check or provider response cannot replace server-side validation.

## 4. Security properties to preserve

These are proposed requirements to verify with the real implementation:

1. An operation remains bound to the intended user, account, application, network and approved action throughout its lifetime.
2. Disconnecting one application removes its authority while preserving unrelated grants. Expired or revoked authority cannot be revived through an earlier callback or unused approval.
3. Approval covers the final recipient, asset and amount. Substituting any of them requires renewed approval.
4. Concurrent retries and duplicate callbacks produce at most one business effect. A transport timeout does not prove that a transaction was rejected; uncertain submissions remain recoverable.
5. Payment acceptance independently validates the required transaction properties and the configured confirmation policy. Reconciliation handles the relevant chain's later changes.
6. Diagnostic output cannot expose private data or grant authority. Logging failure cannot create, approve or repeat an operation.

Availability also matters: define which interrupted operations can resume and which can safely cancel. A cancellation cannot reverse an already completed external transfer.

## 5. Threat review prompts

Use STRIDE as a reminder: spoofing, tampering, repudiation, information disclosure, denial of service and elevation of privilege. The rows below are review scenarios, not assertions of exploitable defects.

| Threat scenario | Proposed control to verify | Useful evidence |
| --- | --- | --- |
| Spoofed user, application or account | Authenticate the actor; authorize the exact resource and action; apply session expiry and scoped revocation | Cross-account, expired-session and revoked-grant tests |
| Altered approval, callback or transaction | Validate authoritative data; bind purpose and context; check freshness; reject replay | Modified-field, replay and concurrent retry tests |
| Disputed or duplicated business effect | Durable operation identity, atomic state transitions and narrowly scoped audit events | Real persistence tests and interrupted-operation recovery |
| Script injection or unsafe browser messages | Contextual encoding, effective CSP, checked origin/source/message contracts and deliberate isolation | Browser tests and response-header checks |
| Forged state-changing browser request | Appropriate CSRF protection, validated request origin and method, and server authorization | Cross-origin and missing/invalid request-proof tests |
| Injection, unsafe paths or unexpected outbound requests | Parameterized queries, bounded schemas, permitted file locations and destinations, TLS verification and redirect policy | Malformed-input, path-escape and outbound-policy tests |
| Information leakage through logs or tooling | Allowlisted fields, bounded retention, restricted access; no sensitive values in reports | Diagnostic output and release-content tests |
| Exhausted memory, provider quota or queues | Request/response limits, pagination bounds, timeouts and appropriate quotas | Boundary and dependency-failure tests |
| Malicious dependency or release input | Minimal reviewed dependencies, locked inputs, controlled CI permissions and identified artifacts | Dependency diff, provenance record and release manifest |
| Administrative privilege escalation | Narrow roles, reauthorization for sensitive actions and reviewable recovery/cancellation rules | Unauthorized-action and state-transition tests |

## 6. Risk decisions and evidence

Prioritize by plausible financial or privacy impact, reachability and existing controls. Fix severe authorization and payment-integrity failures before treating cosmetic cleanup as security progress. Do not invent numerical confidence from an untested model.

For each relevant threat, keep a short record in its issue or module specification:

| Field | Required content |
| --- | --- |
| Scope | Threat ID, module, revision and deployment assumptions |
| Decision | Mitigate, avoid, transfer or explicitly accept; rationale and owner |
| Verification | Named test or review, result, date and evidence link |
| Remaining work | Unverified conditions, residual risk and review trigger |

Use clear states: **planned**, **implemented but unverified**, **verified for this revision**, or **accepted residual risk**. A passing test demonstrates only the conditions exercised. Formal models should state their assumptions and bounds and link modeled actions to code; they do not prove that all backdoors are absent. See [engineering guidance](ENGINEERING.md).

## 7. Keep the model useful

Update the affected section when changing trust boundaries, key custody, permissions, transaction states, dependencies, deployment authority or external protocols. Add a focused negative test alongside a fix. Review incident lessons and newly enabled adapters before release. Preserve established user behavior while tightening the relevant boundary.

Report exploitable details through [SECURITY.md](../SECURITY.md). Public documentation should describe the design and resolved protections without exposing live sensitive data or prematurely publishing an unresolved exploit.

## Reference

[OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) describes decomposition, threat identification, mitigation, and review. The Wallet scenarios and proposed acceptance properties above must be adapted and verified by this project's maintainers.
