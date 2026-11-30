# Security policy

This policy explains how to report and handle security concerns for Coxy Wallet. The [Threat model](docs/THREAT_MODEL.md) records engineering assumptions and required controls; it is not a claim that every control is already implemented or verified.

**Before publishing this policy:** maintainers must fill in a working private reporting channel, a backup contact, and the supported-release table. This draft does not promise a response time or a security-support period.

## Supported versions

| Release or branch | Security support | Support end or next review |
| --- | --- | --- |
| TODO(project): exact maintained release or branch | TODO(project): confirm support status | TODO(project): date |

Remove this placeholder when real support information is available. Do not infer support from a version number, a green badge, or the fact that a deployment is still running. A source release and an operator's deployed revision may differ.

## Report privately

Use GitHub private vulnerability reporting **if it is enabled for this repository**, or the verified private channel below. GitHub reporting availability and setup must be checked for the repository; do not assume it is active.

- **Primary private channel:** TODO(project): verified security reporting URL or monitored address.
- **Backup private contact:** TODO(project): independent, monitored route.
- **Acknowledgement and update targets:** TODO(project): realistic targets agreed by the maintainers.

If the routes are unavailable, an ordinary issue may ask only for a private contact. Do not include exploit details, sensitive evidence, or an affected user's identity in that public request.

A useful report contains the affected release or commit, component, expected security rule, observed behavior, and a minimal reproduction using synthetic data. Explain the suspected impact and any limitations of the reproduction. Provide short, allowlisted diagnostic fields only when necessary.

**Never send passwords, PINs, mnemonics, seed phrases, private keys, database usernames or passwords, tokens, cookies, production configuration, wallet storage, or database dumps.** Maintainers must not request these as proof. Public addresses and transaction identifiers can also link user activity; use synthetic examples wherever possible and avoid unnecessary identifying data.

Do not access another person's account, move real funds, disrupt a live service, or extract private data to demonstrate an issue. This policy does not authorize testing systems you do not control.

## Maintainer handling

1. Acknowledge the report through the private channel and assign an owner.
2. Reproduce the issue using isolated services and synthetic data; record confirmed facts separately from assumptions.
3. Assess affected versions, reachability, required privileges, user impact, and practical containment.
4. Prepare a focused fix, regression tests, and a release or recovery plan. Obtain an independent review of the relevant trust boundary.
5. Coordinate remediation and publication with the reporter. Tell affected operators what action they need to take, without exposing private material.
6. Publish an appropriate advisory after the remediation and disclosure decision. Record affected and fixed versions, remaining limitations, and follow-up work.

Respect confidentiality and restrict access to those handling the report. Do not promise absolute confidentiality or a guaranteed disclosure date. If immediate user protection requires earlier communication, document the reason and coordinate where possible.

## Security engineering expectations

Authorization must be checked for each protected operation. Approvals must bind the intended account, network, application, recipient, amount, and operation as applicable. Retries must preserve the original intent and must not duplicate fulfillment. External responses, browser messages, and dependency updates are untrusted inputs until validated.

Review dependency provenance, locked versions, advisories, and installation scripts. Keep CI checks for untrusted changes separate from deployment authority. Production diagnostics must avoid secret or identifying data and must not expose debug or introspection endpoints.

Tests, static analysis, dependency scans, and formal models provide different evidence. A passing result is not a guarantee that all vulnerabilities or backdoors have been eliminated. Record what was checked, against which revision, and under which assumptions.

## Incident response

The responsible operator and security maintainer coordinate containment and user communication. Restrict affected capabilities where safe, use authorized operational recovery procedures, and preserve necessary evidence under the operator's established access and retention controls. Evidence should remain in those controlled systems rather than being copied into the repository or support tickets.

Do not treat a code rollback as reversal of an on-chain transaction or committed business effect. Confirm state compatibility before restoring a previous artifact. After recovery, document the cause, corrective actions, and verification using sanitized information.

## Reference

[GitHub: adding a repository security policy](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/add-security-policy).
