## Design-first changes

1. Read the design guide, owning feature contracts, applicable policies and impacted consumers. Identify affected rule IDs before editing implementation.
2. Define intended behavior, failure cases and examples in the contract first. Keep observed behavior separate from confirmed intent. When product direction is unclear, record a proposal and the decision needed.
3. Add a failing test before changing behavior. Preserve existing requirements and tests. Never weaken an assertion or rewrite a rule to make a failure disappear.
4. Keep stable IDs and prior decisions. Record changes to accepted intent and retirements in new decisions. For equivalent refactors, document exact changed paths, related rules and verification.
5. Run the project's design checks and affected suites. Review interface changes before refreshing derived files. Include updated design, tests, implementation and results in the same change.
6. Report remaining gaps, impacted consumers, rollout order and rollback when relevant. Keep secrets and production records out of examples and review evidence.
