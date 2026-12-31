---
name: side-effect-safety
description: Design, implement, or review software whose external actions can be duplicated, lost, sent to the wrong target, or completed after cancellation. Use for message senders, bots, job dispatchers, webhooks, payments, deployment triggers, and integrations involving retries, timeouts, queues, reconnects, crash recovery, stop requests, or changing authorization. Do not use for ordinary read-only calls, purely local reversible changes, or an agent performing one requested action.
metadata:
  version: "1.0.0"
---

# Side-Effect Safety

Make each external action traceable, and never turn missing evidence into success, failure, or permission to repeat it.

## Scale to the consequence

First identify the action, its target, and the harm caused by a duplicate, a loss, a late result, or a wrong recipient. Reuse the platform's idempotency, durable queue, or transaction support when its documented guarantees are sufficient. Do not add an intent table or workflow engine to every call. Low-impact actions may accept a documented duplicate or loss instead.

A local record cannot prove that a remote system acted exactly once. State the actual guarantee and its limits.

## Define the operation

- **Identity.** Give one intended action a stable key that survives retries and restarts. Define its deduplication scope and retention. Two legitimate actions with identical content need different keys; a redelivered event does not.
- **Binding.** Tie the key to the target, parameters, and authorization context. Reject reuse with different parameters.
- **Ordering.** When loss or duplication matters, durably record the intent before the external call, or use an equivalent queue or service guarantee. Avoid holding a database transaction open during network calls.
- **Concurrency.** Claim work atomically so two workers cannot dispatch the same operation. An expired lease does not prove that the previous worker failed to act.

## Represent what is known

| State | Evidence required | Allowed next step |
| --- | --- | --- |
| Not dispatched | The call definitely did not begin, or the remote contract confirms non-execution | Dispatch if still authorized |
| Accepted | The remote system acknowledged receipt | Track completion; do not report it as completed |
| Completed | A result matches this operation and target | Record or publish it if still allowed |
| Failed | The remote contract establishes the failure and whether any effect occurred | Handle known partial effects before retrying |
| Unknown | A timeout, lost response, crash, or conflicting evidence leaves execution uncertain | Reconcile before deciding |

Use the project's own state names, but preserve these distinctions. Similar content or nearby timing is not enough to match a result.

## Reconcile before retrying

After an unknown outcome, query the original operation by its identity. An empty lookup proves non-execution only if the service guarantees that the lookup is complete and current.

Retry automatically only when authorization and retry budget remain valid, and either:

- evidence confirms that the original action did not execute; or
- the service guarantees deduplication for the same key and parameters, and the key is still within its retention period.

Otherwise, keep the outcome unknown and give the person responsible the original target, available evidence, and consequences of each choice. Confirmation that a result was checked is not permission to send again.

## Handle stop and changed authority

- Make stop durable and prevent new dispatch from that point. Recheck stop state and authorization immediately before dispatch and before publishing a result.
- A check immediately before a remote call cannot close every race. State the remaining window, and use a remote conditional operation when the consequence requires it.
- Stopping future work does not cancel an accepted remote action. Report cancellation only when the remote system confirms it.
- Keep results of in-flight work for reconciliation, but do not publish them or trigger later steps when the stop or revocation forbids it. Necessary audit records are separate from publication.
- After restart, reconnection, or a changed account, membership, or target, reload authoritative authorization before resuming. Do not silently move old work to a new target.

## Observe and test

Record the operation key or a safe correlation ID, stage, time, attempt, and result category. Exclude credentials and unnecessary payloads.

Test the relevant risks with controlled doubles, asserting both the number of external effects and the reported state:

- duplicate input and concurrent workers;
- failure before dispatch, and remote success with a lost response;
- crash after the external action but before the local result is saved;
- stop or revocation before dispatch, while in flight, and before publication;
- restart with unknown work, and expired deduplication evidence;
- a late result that belongs to another operation.

Doubles verify local decisions, not a provider's guarantee. Confirm that guarantee from its documentation and, when authorized, a bounded real check. Label anything else unverified.

## Work with other skills

Use `evidence-driven-debugging` to diagnose an observed failure. This skill covers the behavior needed to make external actions safe. Follow repository rules for tests, documentation, and review.

## Invoke and integrate

```text
Use $side-effect-safety to review duplicate, unknown-result, and stop behavior in this dispatcher.
```

To apply it consistently, adapt this statement for a consumer's `AGENTS.md`:

```markdown
Use $side-effect-safety when designing, changing, or reviewing external actions
that can be duplicated, lost, or completed after stop or revocation. Reconcile
unknown outcomes before retrying and test the affected failure points. Skip
read-only calls and one-time actions performed directly for the user.
```

Invocation does not authorize real external actions, retries, or access to credentials.
