# Acceptance checks for a receiving project

Run each case independently on a disposable copy after the first baseline. Use real repository files for the positive path. Check the diagnostic names the affected rule or path.

| Trial | Expected result |
| --- | --- |
| Parse a document with a duplicate key, then try duplicate IDs across two valid documents. | Both fail. The parser must reject duplicate keys before schema validation. |
| Resolve a file claimed by a directory and by one exact path. Then add a second exact claim. | The file-specific owner wins first. The duplicate claim fails. |
| Add a production file with no contract. | Fail with its path. |
| Change one shared build input used by two deployable units. | Identify both consumers. Mark unresolved build inputs explicitly. |
| Change a requirement while keeping it observed, or use a proposal to justify a code change. | Fail. Require confirmed intent and an updated linked test. |
| Remove the last test from an accepted rule. | Fail. A gap record cannot waive the accepted-rule schema. |
| Change accepted behavior without a new decision, or edit a historical decision. | Fail each case. Preserve old decisions and add a new one. |
| Record an unchanged refactor using a wildcard. | Fail. Require exact affected paths, rule IDs and equivalence evidence. |
| Change a route policy, response shape or retention declaration without refreshing the reviewed inventory. | Detect drift. Verify the new declaration and its behavior before accepting. |
| Change a feature with a revised rule and linked failing test, then fix the behavior and run all affected checks. | The failing test blocks completion. The corrected change passes with recorded results and reviewed inventories. |
| Run extraction twice against unchanged inputs. | Identical outputs. No requirements or decisions change. |

## Example review outcome

The fictional example contains two feature contracts, five rules, three scenario fixtures and one decision. Three accepted rules reference a UI test path. The observed API rule has no verification link. The conditional-request proposal has no approval. No test has been executed against a real application.

**Next decision.** Verify the service returns a consistent revision and status before relying on UI ordering. Decide independently whether conditional reads are worth their additional cache and authorization cases.
