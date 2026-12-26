# Machine-readable architecture and feature design

**Project adoption guide | Version 1.0 | For engineers, reviewers and coding agents**

Every proposed change should be able to answer four questions. What outcome must the product deliver? Which components can affect it? What must stay unchanged? Which test would catch a regression?

Keep the answers in a versioned `design/` directory beside the code. Use small, structured documents that humans can review and tools can validate. These files guide development and review. They contain no reusable application logic and the product runs independently of them.

## 1. Separate inventory, intent and verification

| Question | Record | Who maintains it |
| --- | --- | --- |
| What is declared in this revision? | Generated JSON inventories of applications, routes, jobs, data objects, interfaces and dependencies | Tools extract declarations. Engineers review changes. |
| What should happen? | YAML feature contracts, shared policies, examples and decision records | Engineers draft rules. The accountable product or engineering owner confirms intent. |
| What actually passed? | Native test results tied to a revision, environment and scenario | The test runner reports outcomes. Reviewers check that assertions cover the requirement. |

A discovered behavior might be a defect. A route inventory can show a declared access policy, while a request test can show whether a denied user receives data. Keep both records.

## 2. Build the initial baseline

1. **Choose one revision.** Record the commit, included projects and explicit exclusions. Read build definitions, registrations, migrations, tests and operating instructions. Flag inaccessible or dynamic inputs.
2. **Inventory the system.** Find deployable applications, shared build inputs, public interfaces, scheduled work, data producers and consumers. Use the stack's build or runtime metadata when source discovery misses registrations. Generate sorted, repeatable snapshots.
3. **Group by responsibility.** Start with user tasks and service responsibilities. A single feature may own a page, handler and query across several folders. Resolve each production path to one contract using the exact path first, then the most specific parent directory. Track all consumers of shared code separately.
4. **Trace a behavior end to end.** Follow the entry point through permission checks, business logic, storage and downstream effects. Compare documentation, tests and implementation. Record contradictions and missing evidence. Repeat across all areas, including background jobs and deployment tools.
5. **Write one rule per independently testable outcome.** Capture the trigger, expected result and relevant failure or recovery case. Link real tests. Import unconfirmed behavior as `observed`. Leave missing links visible.
6. **Review and expand.** Prove the process on one high-risk feature first. Confirm critical rules, exercise real tests and reconcile the inventories. Extend coverage by area. Publish counts by state, unowned paths, unverified rules and unresolved decisions.

For a new project, start from approved use cases and proposed boundaries. Generate the first implementation inventory as code becomes available.

## 3. Organize the repository

| Location under `design/` | Content |
| --- | --- |
| `architecture/` | System boundaries, independently deployed units, shared inputs and generated application inventory |
| `features/` | One YAML contract per coherent feature or service responsibility |
| `policies/` and `ui/` | Shared rules for access, logging, privacy, failure states and interaction. Keep page inventories separate. |
| `data/` and `contracts/` | Data ownership, identity, units, retention, API or event signatures, reviewed snapshots and optional scenario fixtures |
| `decisions/` | Append-only architecture decision records with affected rule IDs and consequences |
| `schemas/` | JSON Schema definitions for YAML documents and structured fixtures |
| `README.md` and `coverage.md` | How to work with the design and a generated index of coverage gaps |

Omit irrelevant categories. Put validation and extraction tools in the project's normal development tooling. Record the design-first process in the repository's contributor and coding-agent instructions.

## 4. Specify behavior in a small contract

This example uses fictional paths. A delayed response must never hide an order cancellation.

```yaml
id: web.order-status
title: Order status
purpose: Show the latest authorized state of the selected order.
owns: [src/orders/status-view.ts]
depends_on: [api.orders]
entrypoints: ['/orders/{orderId}']
data: [orderId, revision, status]
rules:
  ORD-001:
    state: accepted
    feature: Response ordering
    require: Within one authorized order view, ignore older revisions.
    given: Revision 42 says Cancelled, then revision 41 says Shipped.
    expect: Keep Cancelled at revision 42 and show a stale response warning.
    tests: [tests/orders/status-view.test.ts]
```

Use stable, globally unique document and rule IDs. Keep an ID when refining the same behavior. Give independent outcomes their own IDs. For example, loss of permission should clear the display even when the latest revision is cached. Include separate tests for that case and for recovery.

| Rule state | Meaning and allowed use |
| --- | --- |
| `observed` | Initial import of existing behavior awaiting confirmation. Cannot authorize a change. |
| `proposed` | Candidate requirement for review. Record the reason, impact and open questions. |
| `accepted` | Confirmed requirement. Link at least one executable test and run the relevant checks. |
| `retired` | Keep the ID, decision and evidence of removal or replacement. Never reuse it. |

## 5. Apply the design before changing behavior

1. Resolve affected paths to owning contracts. Trace consumers and shared policies. Identify permissions, data meaning, compatibility, deployment order and rollback where relevant.
2. Write or amend the rule and its example first. Confirm the intended outcome. When changing accepted intent, add a new decision recording the direction, reason, affected IDs and consequences. Preserve prior decisions.
3. Demonstrate a failing acceptance or regression test for the intended behavior. Implement the smallest change that satisfies it. Run affected suites, including downstream consumers.
4. Review changes to generated declarations. Refresh only the affected inventories deliberately. Rerun validation in read-only mode.
5. Submit the rule, tests, implementation, inventory changes and results together. Include gaps and rollout steps. For a behavior-preserving refactor, record the exact paths, rule IDs and equivalence checks in an `unchanged` decision.

Use decision kinds consistently. Use `architecture` for a boundary or convention, `change-intent` to revise or retire accepted behavior, `coverage-gap` to explain a missing verification path on an unconfirmed rule and `unchanged` for a scoped refactor. Reference the prior decision in the new record when superseding it.

## 6. Define what blocks integration

| Check | Reject or flag |
| --- | --- |
| Parse and validate | Reject duplicate YAML keys, invalid schemas, duplicate IDs, broken references and missing test paths. |
| Resolve ownership | Reject unowned production paths or duplicate claims on the same path. Report incomplete dependency analysis. |
| Compare with the integration merge base | Reject behavior changes without a relevant accepted rule change and linked test change, unless a documented retirement or equivalent refactor applies. Retirements still need a linked regression test. Require scoped evidence for refactors. |
| Preserve history | Reject deleted rules, overwritten decisions and unexplained loss of test links. Accepted rules always need a test. |
| Detect interface drift | Reject unreviewed changes to generated inventories. A refresh can update derived files only. |
| Verify behavior | Run native tests separately. Report failures, skipped tests and untested cases explicitly. |

**Acceptance test for the framework.** In a disposable change, add an unowned handler, change an access declaration, remove a required test link and edit a previous decision. Try each independently. Each should fail for the expected reason. Then demonstrate one valid change from rule to passing test. A reviewer should be able to start at either the code or the requirement and find the other.

**Optional AI review.** Give a read-only reviewer sanitized, revision-specific evidence. Require each finding to cite its rule and relevant implementation evidence, state what was skipped and suggest a reproduction. Keep output private and advisory. The reviewer cannot approve intent, rewrite rules, change code or send notifications.

## 7. Brief to give another project

> Establish a machine-readable design baseline for this repository. Preserve application behavior during discovery. Identify the revision and scope, inventory all applications and interfaces, and map production paths to feature contracts. For each changed path, provide a lookup returning its owner, related policies, consumers, rules and tests. Separate generated facts from reviewed YAML requirements and test results. Use stable IDs, explicit states, concrete examples and real test references. Surface conflicts and gaps without guessing intent.
>
> Demonstrate one feature end to end, then cover the remaining areas. Add schemas, impact lookup, drift detection, a coverage index and local validation suited to this stack. Document the design-first process in existing contributor and agent instructions. Show a successful check and deliberate failing cases. Return the coverage summary, exclusions, open product decisions and verification results. Keep product fixes separate from baseline creation.
