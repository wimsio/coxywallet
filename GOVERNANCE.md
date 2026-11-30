# Governance

This document sets out the proposed working rules for Coxy Wallet. Maintainers must adopt the policy and complete the project details before treating it as operational.

## Scope and roles

This repository covers the Wallet's public and private components. Contest and MORF have separate ownership and release decisions. DEX is outside the current Wallet improvement work.

Contributors propose changes and provide evidence. Reviewers assess correctness, compatibility, security and clarity. Maintainers decide what can merge and appoint release owners. One person may hold several roles, but cannot independently approve their own change. See [MAINTAINERS.md](MAINTAINERS.md) for responsibilities and contacts.

## Everyday decisions

Use an issue or pull request to explain the problem, proposed behavior and relevant tests. Keep the change small enough for a reviewer to understand. Routine fixes do not need a separate design committee or long proposal.

Changes to authentication, authorization, signing, payments, recovery, dependencies or CI require a knowledgeable reviewer who did not author the change. At least one independent approval is required before merge. A reviewer may ask for specialist review when the consequences exceed their expertise.

Discuss changes to public interfaces, data formats, module boundaries or the development toolchain before implementing them. A short issue with the alternatives, compatibility impact and chosen approach is sufficient. Record the final decision where future contributors can find it.

## Disagreements and conflicts

Discuss evidence and tradeoffs in the relevant issue. An uninvolved maintainer resolves a deadlock and records the reasoning. A maintainer with a personal or commercial conflict must disclose it and step out of the decision where necessary. If no independent reviewer is available, keep the change pending and arrange qualified review.

## Releases and urgent fixes

The release owner records the exact revision, test results, artifact identity, compatibility impact and recovery procedure. Follow [CI/CD](docs/CI_CD.md); publication of a document or a passing build does not authorize a production rollout.

An urgent incident may shorten the normal discussion period. It still needs a narrowly scoped change, an independent review and the relevant checks. Record why it was urgent, what verification was possible, any remaining uncertainty and the follow-up work. Do not silently bypass a failing security check. Operational containment can follow an already approved incident procedure while a code fix is reviewed.

## Version control and compatibility

Use Git branches and reviewed pull requests as the record of change. Identify every release with an immutable tag and exact commit; do not replace a published tag with different code. Keep the changelog, public/private component combination and migration notes together.

Define the supported public contracts before adopting [Semantic Versioning](https://semver.org/). Under that scheme, incompatible public API changes increase the major version, compatible additions the minor version, and compatible fixes the patch version. Storage and deployment compatibility still need explicit release notes. Existing Wallet version labels and filenames remain unchanged until a separate migration is agreed.

**TODO(project):** Confirm the release numbering scheme, supported contracts and maintenance branches.

## Project details

- **TODO(project):** Name the maintainer responsible for unresolved decisions.
- **TODO(project):** Name the release and incident coordinators and their backups.
- **TODO(project):** Record the policy adoption date and link the repository's review rules.

Changes to this governance document use the same reviewed pull-request process.
