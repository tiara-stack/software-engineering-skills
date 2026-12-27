# Incremental repair and review

Use this procedure during an authorized implementation, CI, or review phase.
The worker owns diagnosis, in-scope repair, focused validation, and required
reruns until the phase gates pass. Routine command or review failures do not
need a new repair grant. The coordinator still controls phase transitions,
scope or product decisions, reviewer quota, and shared-resource scheduling.

Keep the approved acceptance contract stable through repair. Verify review
claims against the code and that contract. Fix confirmed in-scope defects and
fix a requirement violation only when the contract approves that requirement.
Record evidence-based dispositions for optional preferences, unsupported
claims, and new feature requests. A review comment or historical workflow
artifact cannot add a product, approval, or tool-version requirement by
itself. Verify tool provenance and compatibility when relevant, without
turning an observed version or checksum into a permanent pin unless the
project or user requires one.

## Repair and validate

1. Diagnose a failure from its actual command, output, exit status, source
   identity, and relevant configuration. Retry only when evidence points to a
   transient failure and the project's retry procedure permits it.
2. Derive a finite coverage matrix from approved requirements and actual
   interfaces. Group equivalent call, import, alias, mutation, and execution
   forms into categories. Include meaningful negative controls where they
   separate intended behavior from accidental matches.
3. Repair the category that produced the reported example. Check public
   behavior against independent inventories or semantics-preserving variants
   when available. Inspect shared analysis and consolidate inconsistent copies
   when the defect crosses them. A broad rewrite is not required.
4. Apply the [related-defect procedure](#related-defect-procedure) when its
   recurrence or transition trigger fires. It requires adjacent counterexamples
   before the next narrow patch, without changing the approved contract or
   adding a repair grant.
5. Read the consuming repository's scripts, dependency scope, and documented
   allowances. Run affected-package checks and affected dependents, including
   required type, configuration, format, lint, and build checks where the
   project permits scoped validation. Respect command ordering. Record carried
   and skipped scope. Broad configuration, schema, dependency, generated-input,
   or uncertain-impact changes expand validation. Keep all required final
   repository checks, CI, and hosted acceptance on the final source. Reuse
   exact-source evidence and rerun only checks invalidated by a change.
   Capture command arguments, working directory, actual exit status, separate
   output streams, relevant source identity, and review records through one
   tested project capture path when available. Keep failed results as failed.
   Do not rerun an expensive successful command only to improve its report.

When related mechanical defects recur, add a contract check at the stable
owning boundary. In a consuming application, examples include deriving all
ownership fields from one resolved object, enforcing identifier bounds at the
parser, and proving staged source contains only owned paths. Keep those tests
with the consuming implementation. This skill repo keeps the reusable guidance.

## Related-defect procedure

Count one round per batch of repairs to the same invariant or transition.
Carry that count across branches, renamed findings, handoffs and
continuations. Duplicate reports add no rounds. Keep separate counts for
independent defects.

1. Batch confirmed actionable findings from the first review. Keep an
   isolated fix small. If lifecycle or deadline transitions interact, map
   adjacent counterexamples across reachable callers and states immediately,
   before editing in any round.
2. Before the second related repair, build or refresh the scenario set below.
3. Before the third, reassess shared enforcement and the
   [PR boundary](pr-grouping.md#choose-the-boundary). Correct the shared
   rule when it fits the approved scope. Otherwise record why a local fix
   is safer or why the owning boundary cannot change.
4. By the fourth, freeze scope expansion. Record independent follow-ups
   separately and continue other eligible work. Keep all required fixes,
   open issues and supporting evidence with the original guarantee.
5. Before the fifth and each later repair, name the unresolved in-scope
   defect and explain why another round is necessary.

These steps never cap necessary repairs, waive a gate, change models or
require a new approval. The worker keeps the current grant for in-scope
diagnosis, fixes, validation and handoff.

Build one small, finite scenario set from the current source and reachable
callers. Key each row to the caller or source path, the transition and state,
the observable result, and its evidence. Include only reachable distinctions.
Consolidate comments from the admitted review batch against that pinned source
before editing. Merge comments only when they describe the same risk. Label
unrelated pre-existing work, optional advice, and deferred qualification
separately from blockers introduced by this change.
For a credential lifecycle repair, rows might cover:

| Reachable case | Observable result to distinguish |
| --- | --- |
| CLI, HTTP, direct controller, and recovery caller | Each reaches the same role, authorization, and ownership checks |
| Legacy record, stale state, or competing owner | Compatibility is preserved; unauthorized or foreign ownership cannot delete current state |
| Retry, duplicate registration, or failed registration | One owner remains; compensation removes only work created by that attempt |
| Interruption, restart, expiry, or delay during an async step | Recovery and cleanup converge without extending an attempt's absolute deadline |
| Cleanup, reconciliation, and negative control | Orphan state is removed; valid state and unauthorized requests remain unchanged |

Use the same shape for other domains. Add roles, legacy variants, or callers
only when they change the outcome. Do not build a Cartesian product. Test each
behaviorally distinct row at the public or authoritative boundary, and record
the assertion, test or trace that proves it. Name uncovered rows and why they
could not be exercised. Reuse valid evidence only when its source, rules,
configuration, reviewer identity, and scenario scope still match. Map changed
or uncertain scope to fresh checks or review. For timing changes, include
fresh, resumed, legacy, expired, and unknown state when reachable, plus delays
during persistence, acknowledgement, cleanup, and report handoff. Within one
attempt, reconstructing remaining time must not move a persisted absolute
deadline later. An explicitly authorized new attempt may get a new deadline
under the approved contract. Check races with competing owners and retries at
the boundary where ownership or expiry changes.

Return a short recurrence note in the existing worker handoff payload when the
trigger fires: invariant or transition, related repair rounds, scenario rows
checked, evidence references, gaps, and whether shared enforcement was
changed or kept local with a reason. Include any boundary decision, deferred
work and reason to continue from the steps above. For an isolated first fix,
the ordinary finding and validation summary is enough. Do not add a receipt schema or
require older handoffs to contain this note.

After a repair, recheck the same rows that could change and add any new
behavioral counterexample the repair reveals. If it shares the invariant or
transition, count its repair in the same recurrence sequence and repeat the
procedure. If a required reviewer or test cannot run because scope, quota, or
authorization blocks it, name the missing row and constraint. Report partial
coverage, keep the review gate open, and resume through the existing grant and
quota process. Do not shrink necessary coverage or skip a final gate to fit a
limit.

## Schedule independent reviews

Treat the configured reviewer list as an ordering of prerequisites. Run every
required predecessor first. Once its prerequisites pass, independent
read-only reviewers may review the same frozen source concurrently when the
consuming project's ordering permits it and each configured quota pool has
reserved capacity. Reconcile shared pool usage and reserve all required
capacity before starting the batch. If a shared pool is unavailable, wait or
run only reviewers whose separate pools have capacity; never skip a reviewer
or exceed a pool.

Prepare independent axis inputs in parallel with unchanged-tool preflights
when neither depends on the other's result. Start each authorized reviewer as
soon as its own input, required preflight, and reserved capacity are ready.
Keep configured prerequisites, including Open Code Review before CodeRabbit
when the consuming project orders them that way. For a consumer that provides
the versioned adapter, read [review preparation](../../agentic-review/references/review-preparation.md)
for the bounded bundle and receipt schemas.

Pin each invocation to its exact source and checkpoint. Record its unique task
or invocation ID, native result or result reference, assigned scope, selected
reviewer and model, and IDs of prior findings assigned for recheck. Keep
reviewer contexts isolated. Give each reviewer only its assigned input
and its own unresolved prior findings. Use the generated-input exception in
the reviewer contract for carried findings. Do not share one reviewer's
findings with another reviewer's initial independent assessment. Collect the
complete admitted batch before editing the source. If a later disposition
creates an unresolved objection for a reviewer, use the existing follow-up
review contract and record that invocation separately.

After any repair, apply the same scheduling rule to the affected review
coverage. If the related-defect trigger fires, reviewers receive the compact
scenario set and review the affected shared transition across reachable
callers, including counterexamples that could falsify the claimed invariant.
Final readiness requires every mandatory reviewer to cover the
final head, with carry-forward only for unchanged scope whose recorded
identities and impact evidence still match.

## Carry review coverage

Pin every review result to the exact source, specification, generated-input
and output, rules/configuration, assigned reviewer, and selected model
identities, plus the scope it covered. After a repair, recheck every unresolved
finding with its assigned reviewer, preserve its ID, and record its updated
status and evidence. Review changed code and affected dependencies. Carry
unchanged coverage only when every recorded identity, assigned reviewer, and
selected model still match and the record names the covered scope and why the
change cannot affect it. A shared-analysis,
configuration, specification, dependency, or generation change invalidates
all coverage it can affect, including when the Git diff is empty. If impact is
uncertain, review that coverage again. For an empty-diff generated-input
change, use the input payload defined in [the reviewer contract](../../agentic-review/references/reviewer-contract.md).

Preserve every configured reviewer and its project-selected model and
authorization. A fresh independent reviewer is warranted when repeated related
findings show that the implementation or test strategy missed a category.
For a risk reviewer, provide pinned code for the missed category, applicable
code-rule excerpts, relevant prior findings for that category, and compact
scenario rows that identify the caller, transition, and source evidence to
inspect. Keep approved requirements and requirement-derived expected outcomes
out of risk-review inputs. For `spec_conformance`, provide the pinned
implementation diff, relevant prior findings for the missed category, and
compact scenario rows, with applicable raw approved-requirement excerpts and
expected outcomes derived from them. The owning worker keeps edits and finding
disposition. Do not use this review to bypass reviewer configuration, quota,
or phase control.

Incremental review applies during repair rounds. After each repair, validate
affected behavior and review changed code, affected dependencies, and carried
findings. Do not restart every reviewer after each repair when coverage remains
valid. Before readiness, account for every configured reviewer on the final
head. Each reviewer must cover changed and affected paths there; unchanged
coverage may carry only under the source, rule, reviewer, model, and scope
evidence above. Rerun missing or invalidated coverage, recheck all unresolved
findings, and pass all required repository checks and CI on that head. When
hosted review is configured, it must be accepted on the final head. Keep
additional consuming-project gates intact.
Report partial coverage as partial. See [agentic-review's coverage ledger](../../agentic-review/references/checkpoints-and-ledger.md)
for source and rule identity records.
