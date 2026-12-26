# Machine-Readable Architecture

**Make software intent as explicit as its implementation.**

Machine-Readable Architecture (MRA) is a language-independent way to keep design decisions, behavioral rules and verification evidence alongside code. Engineers and coding agents can trace a proposed change from a source file to the behavior it must preserve and the test that would catch a regression.

[Read the adoption guide](Machine-Readable-Architecture.md) · [Explore the starter kit](starter/) · [Download the guide and kit (ZIP)](https://github.com/Axial-SQL/MachineReadableArchitecture/archive/refs/heads/main.zip)

## A change worth catching

An order page shows **Cancelled** at revision 42. A slower request arrives a moment later with **Shipped** at revision 41. Both requests succeeded. Which status should the customer see?

The team records the answer in a [feature contract](starter/example/order-status.yaml). This excerpt gives the rule a stable ID and names the test responsible for it.

```yaml
ORD-001:
  state: accepted
  feature: Response ordering
  require: Within one authorized order view, ignore older revisions.
  given: Revision 42 says Cancelled, then revision 41 says Shipped.
  expect: Keep Cancelled at revision 42 and show a stale response warning.
  tests: [tests/orders/status-view.test.ts]
```

Now suppose a refresh returns HTTP 403. Keeping the last known status would expose protected information. A second rule, `ORD-002`, clears the view. The [decision record](starter/example/ADR-001.yaml) explains why, and the [three scenarios](starter/example/refresh-cases.json) show the expected results for late responses, revoked access and recovery.

The [service contract](starter/example/orders-api.yaml) also exposes an assumption. The UI relies on the API returning a status and revision that belong together. That guarantee is still marked `observed`. A reviewer can see exactly what needs confirmation before release.

## Three questions for every change

| Question | Evidence | Who maintains it |
| --- | --- | --- |
| What does the code declare? | Generated inventories of routes, components, data objects and dependencies | Project tools extract the facts. Engineers review changes. |
| What should the product do? | Versioned YAML rules, examples and decision records | People responsible for the product confirm intent. |
| What did we verify? | Test results tied to a revision, environment and scenario | The project's test suite runs the checks. Reviewers examine coverage and gaps. |

Keeping these records separate prevents a newly discovered bug from becoming a requirement just because a tool found it in the code.

## Start with one feature

1. **Map the feature.** Pick a behavior where a regression would matter. Identify the entry point, owning files, consumers and dependencies. The [example route](starter/example/http.json) shows one way to link a handler to its contract.
2. **Write a rule.** Describe one concrete input and its expected outcome. Mark existing behavior as `observed` until someone responsible for the feature confirms it. Give each accepted rule a real test.
3. **Prove the rule.** Show that the test catches the failure, then run it against the corrected implementation. Record what passed, failed or was skipped.
4. **Review the change together.** Keep the rule, test, implementation and relevant decision in the same review. Use the [acceptance checks](starter/Acceptance-checks.md) to see whether your tooling catches missing ownership, broken links and design drift.

For a team or coding agent, [section 7 of the guide](Machine-Readable-Architecture.md#7-brief-to-give-another-project) provides a copy-ready adoption brief. The [contributor instructions](starter/AGENTS-addition.md) can be adapted to an existing repository.

## What's included

The [starter kit](starter/) contains two JSON Schemas, a fictional order-tracking example, a decision record, scenario data and a checklist for evaluating your own tooling. The schemas validate document structure. Your project supplies the inventory extraction, cross-file checks and executable tests. The example paths illustrate how to connect those pieces.

The approach works with your existing language, build system and test runner. It requires no application runtime dependency or AI service.
