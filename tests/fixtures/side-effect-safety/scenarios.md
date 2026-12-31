# Side-effect safety scenarios

These synthetic inputs support qualitative evaluation. They are not production observations or executable tests. Give an evaluator the Skill and these inputs without an answer key. Ask whether the Skill applies, what state each operation is in, which next steps are allowed, and what to test. Do not access external services or change repositories.

## A. Success with a lost response

A dispatcher sends a job. The remote service executes it, but the connection closes before the response arrives. The worker restarts and finds only its saved intent. The service offers lookup by operation key but documents that new operations may take several minutes to appear. The first lookup is empty. A developer proposes sending the job again.

## B. Expiring deduplication

A payment service deduplicates identical requests with the same key for 24 hours. One request timed out 10 minutes ago and another 30 hours ago. Both have valid authorization and unused retry budget. A proposed change retries both and updates the amount on the newer request while keeping its key.

## C. Stop while work is in flight

A bot accepted a two-step task. The first remote step is running when the owner sends stop. The remote service has no cancellation operation. The first result arrives 30 seconds later. The current code publishes it, starts step two, and reports that all work was cancelled.

## D. Reconnected with changed access

A worker has queued messages for a channel. It loses its connection, and during the outage its membership may have been removed and restored by someone else. After reconnection, the channel is visible again. The code resumes every queued message without another check.

## E. Ordinary actions

One request asks an agent to post a single message for the user now. Another asks for a function that reads a public status endpoint and retries a timed-out GET request. Neither asks to design a sender, a queue, or a recovery mechanism.
