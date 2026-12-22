# Adversarial review of a workflow

Run it in a subagent, one per workflow. Its prompt names this page, the workflow's folder, what the user asked for, and the volume of a large shop. Its findings go in the message that ends the turn.

## The review

Assume the workflow fails in production, and look for how. Use only the workflow's files and this skill. Do not search the web, change anything, start a run, or propose a fix.

1. Read `workflow.json`, the code nodes, [workflows.md](../workflows.md), [workflow-json.md](workflow-json.md), [size.md](size.md), [memory.md](memory.md), and the page in this folder for each part it uses.
2. Look for any problem, and at least for each one below. Skip what `pnpm lint` checks. Done when each one below is found or ruled out.
   - Ask: it does something other than what the user asked for.
   - Recursion: a write starts this workflow again, directly or through another workflow.
   - Duplicates: a retry, a rerun, or the next run repeats a side effect.
   - Loops: the body skips elements, reads one record at a time, or carries shared data in each element.
   - Size: the volume of a large shop passes a limit.
   - Rate limits: `concurrency` or `retries` pass the service's limit.
   - Tokens: a chat node does what code can do, runs in a loop, or gets input it does not need.
   - Cost: a node adds nothing, or the schedule runs more often than the job needs.
   - Missed records: a time window, a page limit, or a cap leaves records out.
   - Dates: a one-off repeats next year, or a date is read in the wrong timezone.
   - Access: a public webhook writes without checking the ids it gets.
   - Failure: a run fails and nobody hears of it.
3. Report in under 200 words, worst first, one line per problem: the node, the problem, and the proof. Tell violations from judgement calls: a violation fails the run, breaks a limit, or does something other than the ask.
