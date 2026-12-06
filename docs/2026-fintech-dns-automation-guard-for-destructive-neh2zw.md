# 2026 Fintech DNS Automation Guard for Destructive Cleanup During Hostname Cutovers

Keep the previous hostname target available through a fintech cutover by blocking destructive cleanup until a recorded plan matches the published records. The least complex starting point is a DNS automation guard around the existing worker. In a hypothetical payment callback migration, the page reads “callback hostname differs from approved target.” The on-call sees a completed cutover job, a pending cleanup job, and a record observation that disagrees with the plan. Those are example alert fields, not an incident report.

Short answer: require an exact resource allowlist, a separate explicit deletion flag, and a durable intent log before executing a destructive DNS operation. Bind all three to the same plan revision and expected record state. Reject drift and preserve the rollback target. A successful job status alone is insufficient evidence to authorize cleanup.

The engineering question is where to put that decision so a delayed or repeated queue delivery cannot silently turn yesterday's permission into today's deletion.

## How should a DNS automation guard detect destructive cleanup drift?

Work backward from the page. The proposed earlier signal is a disagreement between the approved cutover plan and an observation of the published record set. For this example, the plan moves `callbacks.payments.example` from `old-target.example` to `new-target.example`. Both names and all thresholds below are illustrative configuration. The plan also identifies the old target as a rollback dependency. Cleanup permission must refer to that dependency explicitly; it must not follow automatically from “migration complete.”

Keep three separate pieces of evidence: what the operator approved, what the worker attempted, and what the observer read. Joining them by hostname alone loses the distinction between two revisions of the same migration. Join by plan revision and operation identity as well. If a revision changes the expected destination while an older cleanup message remains queued, the guard should reject that older message without mutating anything. That rejection is useful evidence about stale work, not a reason to retry with broader permissions.

Pause the deletion.

This note treats drift detection as a change-control problem. The primary question is whether published state still agrees with the authority behind a destructive action. Availability measurements help determine urgency, but they do not establish permission. A healthy callback endpoint can coexist with an obsolete cleanup plan.

For the runbook, the first action is to preserve the observation and plan identifiers. Then compare them before replaying a job. Replaying first discards the chance to understand whether the worker was acting on stale intent.

## Bind destructive permission to a specific plan

Use an allowlist of exact resource identifiers within an explicit administrative scope. In this proposed design, scope, resource, and revision are opaque identifiers supplied by the controller. Reject empty values. Do not interpret suffix matches, wildcards, or an entire account identifier as permission to delete one record. A hostname string alone is too ambiguous for the authorization contract defined here.

The explicit flag is independent of the allowlist. An allowlisted resource with deletion disabled must still fail closed. So must a delete-enabled request for a different scope. Requiring both introduces an extra operator step, but it makes a routine reconcile distinguishable from a destructive request in code review and in the audit trail.

The intent record should identify the operation, approved revision, expected state fingerprint, target resource, and requested effect. Record authorization upstream and carry its reference into the plan. A log entry proves that an attempt was recorded; it does not prove that the operator had authority or that deletion succeeded. Keep those meanings separate.

A rollback dependency is another independent veto. The approval that moves traffic does not implicitly approve removing the previous target. Define a later retirement decision that releases that dependency after the team's rollback criteria have been satisfied. This costs some retained state and review time. It also keeps rollback from depending on reconstructing information that cleanup just removed.

## Put the guard at the worker boundary

The following Go example defines a proposed internal contract, not a public service API. It covers one destructive operation and assumes that authentication and approval verification happen before this function is called. The allowlist must come from trusted policy, not from the queued message being authorized. Both the plan and policy must be immutable for the call.

```go
package guard

import (
	"context"
	"errors"
	"fmt"
)

type Resource struct {
	Scope string
	ID    string
}

type Plan struct {
	OperationID         string
	Revision            string
	ApprovalRef         string
	Target              Resource
	ExpectedFingerprint string
	AllowDelete         bool
	RollbackRequired    bool
}

type Intent struct {
	Plan
	Effect string
}

type IntentLog interface {
	// Persist durably before returning nil. Repeated identical intents
	// succeed; a reused operation ID with different content fails.
	Append(context.Context, Intent) error
}

type Publisher interface {
	// Return the current approved revision and observed fingerprint.
	Inspect(context.Context, Resource) (string, string, error)
	// Atomically recheck revision and fingerprint, then delete.
	// Repeating the same operation ID returns its stored outcome.
	// Reject reuse of that ID with a different plan.
	DeleteIfUnchanged(context.Context, Plan) error
}

func Delete(ctx context.Context, p Plan, allowed map[Resource]bool,
	log IntentLog, publisher Publisher) error {
	if p.OperationID == "" || p.Revision == "" || p.ApprovalRef == "" ||
		p.Target.Scope == "" || p.Target.ID == "" ||
		p.ExpectedFingerprint == "" {
		return errors.New("incomplete deletion plan")
	}
	if !allowed[p.Target] {
		return errors.New("resource outside deletion allowlist")
	}
	if !p.AllowDelete {
		return errors.New("explicit deletion flag required")
	}
	if p.RollbackRequired {
		return errors.New("rollback dependency still required")
	}
	revision, fingerprint, err := publisher.Inspect(ctx, p.Target)
	if err != nil {
		return fmt.Errorf("inspect published state: %w", err)
	}
	if revision != p.Revision || fingerprint != p.ExpectedFingerprint {
		return errors.New("plan or published state drifted")
	}
	if err := log.Append(ctx, Intent{Plan: p, Effect: "delete"}); err != nil {
		return fmt.Errorf("persist deletion intent: %w", err)
	}
	return publisher.DeleteIfUnchanged(ctx, p)
}
```

The last method carries the hardest requirement. A preliminary read followed by an unconditional delete leaves a gap in which another writer can change the record. The publisher adapter must enforce the conditional mutation contract at the mutation boundary. The main limitation is that this guard cannot provide safe automatic deletion through an adapter that lacks conditional mutation. In that case, choose a controlled retirement procedure with a single authorized writer and explicit review. A second read can reduce the interval, but it can't make that interval disappear. The trade-off is additional coordination and delayed cleanup rather than an unsupported safety guarantee.

The fingerprint is also a contract. Define a stable representation of exactly the record fields whose changes should invalidate approval. Store those fields alongside the digest so an operator can explain a mismatch. Hashing an arbitrary response body would make harmless representation changes indistinguishable from meaningful drift.

Persisting intent before mutation deliberately permits an intent with no completed effect. A worker could stop between those steps. Record the eventual outcome separately, and reuse the same operation identity when recovering an uncertain attempt. The conditional publisher must check its stored outcome before treating an already completed deletion as fresh drift. Generating a new identity on every retry defeats that contract.

## Instrument the decision and test the rollback path

Change instrumentation so that the page can explain the guard's decision. Emit a bounded reason such as `state_drift`, `stale_revision`, `rollback_required`, or `intent_write_failed`. Put operation identities and resource identifiers in structured logs; keep metric dimensions bounded. Track observation freshness separately from agreement. An old observation is insufficient evidence of present agreement, even if its fingerprint matches the plan.

Use a deployment rehearsal to verify the boundary before enabling cleanup. These cases exercise different failure paths:

| Rehearsal input | Required result |
| --- | --- |
| Exact allowlist entry, deletion flag absent | Reject before intent persistence or mutation |
| Correct resource ID in a different scope | Reject as outside the allowlist |
| Old plan revision delivered after a new approval | Reject as stale work |
| Published state changes after inspection | Conditional mutation rejects the change |
| Intent persistence fails | No deletion |
| Worker repeats an operation after an uncertain response | Recover the stored outcome under the same identity |
| Previous target remains a rollback dependency | Reject cleanup |

Exercise recovery as well as rejection. The operator should be able to locate the approved previous target, determine which mutation actually completed, and request restoration through the same approval and observation discipline. Do not infer restoration from a successful enqueue. Require an observation that matches the restoration plan before declaring that step complete.

Keep the resource boundary narrow. RFC 7489 specifies DMARC policy discovery through DNS TXT records, including the `_dmarc` naming convention. That is a reason to distinguish a callback hostname change from broader domain retirement: an approval covering the callback record supplies no evidence about whether mail policy records may be removed. This guard deliberately rejects domain-wide deletion unless a separate plan enumerates and authorizes that scope.

## Tune the page around actionable drift

A proposed initial rule is to page after 2 consecutive fresh observations disagree with the active plan, while rejecting destructive work on the first mismatch. Two is a starting configuration for rehearsal, not a measured optimum. The observation interval and freshness limit belong in the runbook so the team can calculate how long this rule might delay notification. Missing observations need their own signal; they must never count as agreement.

Keep rejection immediate.

The notification threshold has a different job. Paging on every expected intermediate observation can interrupt the on-call during an otherwise approved cutover. Waiting too long can leave unexplained drift unresolved while cleanup remains blocked. Correlate the page with the approved transition window, an attempted destructive operation, and service impact; use those facts to choose urgency without relaxing the deletion guard.

Review false positives after rehearsals and real changes. Count pages that required no action, record which expected transition produced them, and adjust the notification policy with that evidence. Raising the deletion threshold to quiet the pager would trade away the rollback protection the guard exists to provide. The cost of a bad paging threshold is operator attention; the guard should continue preserving the previous target while that threshold is tuned.

## Further reading

References:

- RFC 7489, Domain-based Message Authentication, Reporting, and Conformance, particularly policy discovery and DNS record publication: https://datatracker.ietf.org/doc/html/rfc7489
