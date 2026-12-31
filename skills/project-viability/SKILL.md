---
name: project-viability
description: Decide whether a software project or major initiative should start, continue, shrink, change course, or stop. Use when proposing a new product, tool, or costly self-built replacement; choosing a first-version scope; reassessing work that keeps consuming time without reaching a user goal; hitting an agreed budget or exit condition; or closing a project and extracting lessons, including after the user has already decided to stop. Do not use for routine features, small fixes, implementation the user has already decided on, or diagnosing an individual failure.
metadata:
  version: "1.0.0"
---

# Project Viability

Spend the least needed to learn whether the work deserves more. The user owns the investment decision; provide evidence, a recommendation, and its uncertainty.

## Enter at the current decision

Run only the stage the decision needs. Do not replay earlier stages when their conclusions still hold.

| Decision | Stage |
| --- | --- |
| Should this be built at all? | [Start](#start) |
| What must the first version contain? | [Scope](#scope) |
| Is more investment justified? | [Continue or stop](#continue-or-stop) |
| The user has decided to stop, or the work is finished | [Close](#close) |

Keep the answer in the conversation or the project's existing decision record. Do not create a new document type or approval step for it.

## Start

1. **State the net benefit.** Name who benefits, the outcome they cannot get acceptably today, and the evidence. Frequent use is one source of value; a rare high-value task, lower cost, privacy, or control can also qualify. If no evidence supports a benefit, recommend not building yet.
2. **Test the closest alternatives.** Try the user's core task in tools that are accessible and authorized, including ones they already use. Reading a feature list is not a trial. If a trial is impossible, mark the comparison unverified. Do not register accounts, pay, or upload data just to complete the research.
3. **Compare real options.** Consider using an existing tool, configuring or combining tools, building only the missing part, and doing nothing. Include maintenance, not just initial construction.
4. **Attack the riskiest assumption first.** List the assumptions that would make the project pointless if false. Rank them by impact and uncertainty. Verify the top one through the smallest real path before investing in sign-in, packaging, settings, or visual polish. Mocks cannot validate an external dependency's actual behavior.
5. **Price unstable dependencies.** For undocumented formats, private interfaces, or behavior a vendor may change, record who will maintain compatibility, how breakage will be noticed, and when to abandon the dependency. Prefer a supported interface when it achieves the same outcome.
6. **Agree on limits before starting.** Set a budget and exit conditions tied to the user goal, using measures that can actually be observed: elapsed time, number of real trials, spending, or impact on the user. If the user has not set one, propose one instead of inventing a commitment.

## Scope

- Keep what is needed to prove the core benefit with a real user task. Defer the rest and name what would justify adding it.
- Challenge accepted requirements openly when they block the smallest useful version. Do not drop them silently.
- Keep safeguards proportional to actual consequences. Reduced scope never removes necessary security, permission, privacy, or data-loss protection.
- If the core assumption is still unproven, do not count progress on surrounding features as progress toward viability.

## Continue or stop

Reassess when a limit is reached, the core assumption fails, a suitable alternative appears, or remaining work grows without bringing the goal closer.

- **Count by user goal.** Time and attempts accumulate across hypotheses, scripts, tools, sessions, and handoffs. Renaming or splitting the task does not reset them. If past usage was not recorded, say so instead of estimating it as fact.
- **Compare future cost with future benefit.** Past effort is not a reason to continue. Reusable output counts only for the value it will still provide.
- **Separate outcomes.** State what works for the user now, what passed only in isolation, and what remains unverified. Test counts and component success do not establish project value.
- **Recommend one path.** Continue with a new explicit limit, reduce the goal, change the approach, or stop. Explain what evidence would change the recommendation.

At an agreed limit, stop the restricted activity and return the decision to the user. Work outside that limit, such as organizing existing evidence, may continue within its authorization. Do not extend the limit yourself.

## Close

1. Record the decision, reason, usable scope, conditions of verification, and unfinished or unverified work in the project's existing location.
2. Make current entry points show the new status, so old plans and authorizations are not mistaken for active work.
3. List running processes, scheduled work, external services, and local data left behind. For credentials, record only whether they remain and what still needs handling, never their values or other secrets. Do not stop, delete, revoke, publish, commit, or push without the applicable authorization.
4. Keep a lesson only if project evidence supports it and it would change a future decision. Identify reusable code by location; do not build a shared library for hypothetical consumers.

## Work with other skills

Use `evidence-driven-debugging` to investigate a specific failure, `reconcile-project-state` to check completion or synchronization, and `documentation-governance` to place the closing record. This skill decides whether further investment is worthwhile. When those skills are unavailable, follow the repository's rules.

## Invoke and integrate

```text
Use $project-viability to decide whether this project should start, continue, or stop.
```

To apply it consistently, adapt this statement for a consumer's `AGENTS.md`:

```markdown
Use $project-viability before starting a new product or costly self-built tool,
when an agreed budget or exit condition is reached, and when considering whether
to stop a project or closing one. Count time and attempts by user goal. Skip
routine features, small fixes, and implementation the user has already decided on.
```

Invocation does not authorize purchases, account creation, external trials, or cleanup.
