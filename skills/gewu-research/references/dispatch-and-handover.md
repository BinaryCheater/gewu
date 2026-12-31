# Dispatching work and handing over

**Purpose**: in a new session, the next agent sees only the text that was left. A thought that was not written down does not exist for it.

## Handing over

1. Hand over the line as it stands now. Cover four things: what the conjecture is, what it came from and which result changed it; the strongest counterexample and the oddities still unexplained; the cheap check most likely to overturn it next; which paths were given up and why.
2. For what is already in `record.md` or the work's `README.md`, give the path. Do not copy it out.
3. Keep guesses, estimates and measurements marked apart.
4. Say where the per-item results, raw outputs and model weights are. Say three more things: which bugs were fixed along the way; which data that invalidated, with the old files deleted or marked invalid; which conclusions may already have been found by others, and whether anyone has looked.

## Dispatching

5. Say why the work is being done and what to hand back. Do not prescribe how.
6. For an exploratory worker, use this brief and fill in the gaps:

   > The conjecture on this line is now …; its rival is …; what we still cannot explain is …. When you are done, hand back what the conjecture has become, which result changed it, the strongest counterexample and the cheapest check likely to overturn it. You may go beyond the data; you may not contradict it. If nothing changed, say so. Separately flag one or two surprising, well-supported findings or striking unexplained anomalies that might otherwise get lost, each with a path to the evidence. If none stand out, say so; do not make any up. Keep the data, scripts and full logs as usual.

7. Have the worker start from the rawest material, the raw outputs and per-item results, and not from a summary somebody else has digested. Also say what, apart from the worker and us, could show that the result is right, such as a question with a known answer or an independent recomputation.
8. Also give: the paths of the files to read, where it may write, and the limits on time and compute. Where the user said something about this, include their exact words.
9. Have the worker read `gewu-research` first.
10. Do not write "you are an expert in X", and do not keep urging it to be bold. What changes its thinking is what it has to hand back.
11. Dispatch independent pieces that can run in parallel, work that needs fresh eyes and reading that would fill your context. Keep the continuous thinking in which each step depends on the last. Run only as many lines as you can follow properly.
12. As Manager, split the question, compare what the workers learned and check where they disagree. Write a script or run a test yourself when that settles a key point faster. With several lines under way, it usually pays to delegate the heavier coding and GPU runs: they can fill your context, tie up shared compute and make it easy to overlook a worker's discovery in favour of your own line.
13. Workers leave changes of mind in their own `work/…/README.md`, not in progress messages. The Manager reads these together at its own pace and relays what affects other lines. Interrupt the Manager only for a leak in shared data, a faulty baseline or a decision that blocks work; warn affected workers promptly through the Manager.

## Taking it back

14. A worker saying it is done does not mean there is a conclusion. Check that it answered the question that was asked, and re-check the numbers the main judgement rests on.
15. Judge for yourself whether the conjecture changed. Record the change as in [point 7 of gewu-research](../SKILL.md#7-required-when-the-idea-changes-record-the-change). Check the flagged surprises against their evidence even when they do not fit your account.
16. Explain the result to the user. Do not paste in what the worker handed back.

The comparison behind point 10 is in [examples.md](examples.md).

## Closing multi-agent or long-running autonomous research

The Manager starts a fresh, independent session for a read-only blind review, never a follow-up with a research worker. Give it the question, claims and evidence paths, not the prior discussion or the exploratory brief. Ask it to check the main claims, denominators and exclusions against the underlying data, look for inconsistencies, confounders and counterexamples, and report discrepancies without editing anything.

The Manager weighs all lines and the review, then writes the standalone report in `reports/` or appoints someone else to draft it and finalises it personally. Never assign the draft to the reviewer. See `gewu-write`.
