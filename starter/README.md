# Machine-Readable Architecture starter kit

Start with the [adoption guide](../Machine-Readable-Architecture.md). [Section 7](../Machine-Readable-Architecture.md#7-brief-to-give-another-project) is a short brief for a team or coding agent.

## Trace the example

The order-tracking application is fictional. Its source files and test paths illustrate the relationships a real project would record.

| File | What to look for |
| --- | --- |
| [order-status.yaml](example/order-status.yaml) | The view owns three accepted rules for late responses, revoked access and recovery. |
| [orders-api.yaml](example/orders-api.yaml) | The service owns the handler. A versioning guarantee still needs confirmation and conditional reads are only proposed. |
| [http.json](example/http.json) | The route, access policy and handler map to the service contract. |
| [ADR-001.yaml](example/ADR-001.yaml) | The decision explains when to compare revisions and when to clear the view. |
| [refresh-cases.json](example/refresh-cases.json) | Each scenario links a rule to ordered inputs and expected observations. |

## Adapt the kit

1. Create a `design/` directory in your project. Copy the [schemas](schemas/) and adapt the examples to a real feature. Review the rules and replace the fictional paths with real ones before accepting any requirement.
2. Parse YAML with a safe loader that rejects duplicate keys. Validate each parsed contract against the [feature schema](schemas/feature.schema.json) and each decision against the [decision schema](schemas/decision.schema.json). Both use JSON Schema Draft 2020-12.
3. Implement ownership lookup, cross-file checks, inventory extraction and version comparisons with your project's tools. Keep human decisions outside automatic regeneration.
4. Adapt the scenario inputs to the product. Have your test harness feed them to the actual implementation and assert the expected observations. A test path by itself records no result.
5. Adapt the [design-first instructions](AGENTS-addition.md) to your existing contributor guidance. Try the [acceptance checks](Acceptance-checks.md) on a disposable copy of your project.

The kit supplies documents and examples. It includes no application code, test runner, validator or runtime dependency.
