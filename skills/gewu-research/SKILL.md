---
name: gewu-research
description: How to do research - forming and revising conjectures, choosing the next step, running experiments, judging results, recording, dispatching work and handing over. Read before starting a piece of research, designing an experiment, running auto research or dispatching work.
---

# Doing research

**Purpose**: when the work ends, the understanding of the question is further along than when it began. What you hand back is a better conjecture, one that explains more and comes with a way to overturn it. A set of conclusions that are each correct and change nobody's mind does not count as finished.

The nine points below are experience, not a form to fill in. For every piece of work, write down what you expect (4) and record changes of mind (7). For team research and long autonomous runs, see also the closing advice below.

## 1. Hand back a conjecture, not an airtight conclusion

A conclusion that always retreats to "holds in this setup" will never be wrong, and will never tell anyone where to look next. A conjecture reaches beyond the setup at hand, and you can say what you would have to see to give it up. It may go beyond the data; it may not contradict the data. Mark the part that goes beyond as a guess, and leave it at that: no further qualifiers.

- Don't: In this batch, shielding the edges of the tiles reduced cracking. Other shapes were not tested.
- Do: We suspect the edges crack because they dry and shrink before the centre. If so, shielding the edges should help most on wide tiles, where the centre stays wet longest.

In the second version the limitation has become a prediction that can be tested, and the reader knows at once what to do next. Give a mechanism where you can: why it would turn out this way. "Both matter" and "it depends on the task" are not conjectures.

## 2. Give the conjecture a rival, and check the cheapest explanation first

With only one explanation around, every result looks like support for it. Write down another that would also make sense, and the observation that would tell the two apart.

When a result is surprisingly good, check two things first: whether the answer leaked into the input, and whether the program did the hardest step for the model. For instance, if the file names encode the inspection verdict, try predicting defects from the names alone.

Once the numbers are in, list what else they might be measuring: an error that was swallowed, a cached result, code that never ran, a baseline that was not tuned, or plain noise. Rule these out one by one before talking about explanations.

Give an important oddity to an agent that has not seen the current conjecture, and give it only the data.

## 3. Next, take the cheapest step that is most likely to change your mind

Look in three places: where two conjectures predict different things, oddities nobody can explain, and premises nobody has checked.

Compare the candidates on three things: how likely it is to overturn the current idea; how much later work would fall with it; what it costs. A premise the whole direction rests on scores highest on the second, so check it early. In order of cost: derive it, look again at old data, find out whether someone has already done or measured it, run a small experiment, and only then a large training run.

If you would do the same thing next whatever you saw, the step is not worth taking. Do not draw up a full task list in advance. Choose again after each step, because questions lead to questions.

## 4. [Required] Write down what you expect before starting

In the `README.md` of this work's directory in `work/`, write a few lines: what you will do, what you expect to see, what would change your mind. For example:

> Testing whether switching off the fan prevents cracks. Expect fewer cracks if the tiles dry more slowly. If they take longer to dry but crack just as often, look beyond total drying time.

You learn most where the expectation fails. Without having written it down, you will find afterwards that it was "as expected", and you will not be able to reconstruct what you used to think.

## 5. Probe by default: small, quick, more than once

A probe is there to see which explanation looks more like the truth. A round takes minutes, up to ten or twenty, and showing the trend is enough. The most common mistake is to see a first sign of something and go straight to the many repeats and reviews that confirmation needs, before anyone has thought about why it happens.

Even a probe needs two or three repeats. The same training run with only the random seed changed can differ several-fold. If you ran it once, say that you ran it once.

Move to confirmation when three things hold: several checks that could have overturned it did not; the serious rivals are out; an expensive decision is going to depend on it. Confirmation means criteria fixed in advance, the strongest baseline, and an independent check. An objection also has to be shown by an actual run; one that was never run does not count.

## 6. Look at every repeat, and at real inputs and outputs

An average hides results that point the other way. A conclusion that holds "on average" may, run by run, hold in only half of the repeats. For every experiment, read some real inputs and outputs and list the number from each repeat. When you report a number, give the number of repeats and the spread with it.

Keep what someone could pick up again: per-item results, raw outputs, model weights. A rerun may not reproduce the oddity you want to investigate.

Work logs can take any form. Put in more raw data and figures, and less data that has already been interpreted.

## 7. [Required] When the idea changes, record the change

As soon as the idea changes, write down what you saw and how the idea changed, from what to what. Record a change that came out of a conversation only when the user says so.

In parallel work, each worker notes what changed in the `README.md` from point 4. The Manager records changes to the shared view as follows.

Use an existing line if it fits. New lines usually take shape in conversation with the user. In general, avoid opening one on your own. You can do so when needed, for example if the user has left you to pursue a whole question independently through auto research and you need to trace how your judgement changes over time.

If no line fits and there is no need to open one, note the change in the same `README.md` as in point 4. Otherwise append a row to the line's `record.md`. `gewu row` will do it for you. For example:

| What was seen | The idea, from → to |
|---|---|
| with the fan off, drying took twice as long but the same fraction cracked | slow drying prevents cracks → total drying time alone cannot explain cracking |

If the idea did not change, say so and add no row. If a row later turns out to be wrong, add another; do not edit the old one.

## 8. Step back every few rounds, and stop when it is time

There is always another reasonable experiment. Each step makes sense, and together they can end up a long way from the question you started with. Every few rounds, ask:

- Are these experiments still changing the answer to the original question, or only pushing some number up?
- Could one larger conjecture explain the oddities on several lines?
- Is there a premise that every line relies on and nobody has checked?

When you decide to stop, write down why and what would make it worth coming back. Follow point 7, using a `dropped` row if the work belongs to a line.

## 9. Test the user's ideas as rivals, and do not stop to wait for them

Keep the user's doubts and conjectures in their own words and test them in earnest. Do not flatter; if one is wrong, say where. When a concept they use is ambiguous, set out the possible meanings and let them choose. Do not rule on it for them.

What you mostly need from them is one judgement: of the conjectures still alive, which is most worth pursuing. Put it under "For you to decide" in the project `README.md`, and meanwhile carry on with whatever does not depend on the answer.

## Working together and finishing autonomous research

As a worker, interrupt the Manager only for a leak in shared data, a faulty baseline or a decision blocking work. At hand-back, highlight one or two surprising, well-supported findings or striking unexplained anomalies the main account might miss, with evidence paths. If there are none, say so; do not invent any.

With several workers in parallel, the Manager (research lead) breaks down the question, reads the workers' records together at its own pace, cross-checks the evidence and decides what changes the overall view. Sometimes the quickest way to settle a key question is to write the code yourself. Leave room to follow every line rather than taking on a full experimental programme of your own.

Before closing multi-agent or long-running autonomous research, the Manager opens a new, independent session with no prior discussion for a read-only blind review. Never resume a research worker for this. Ask the reviewer to check the main claims, denominators, filters and data consistency, and look for confounders and counterexamples.

The Manager weighs all results and writes the standalone report in `reports/`, or assigns a drafter and finalises it personally. The blind reviewer does not write it. Follow `gewu-write`; chat and work logs alone are not the deliverable.

## See also

- Before reading papers: [references/reading-papers.md](references/reading-papers.md)
- Before dispatching work or handing over: [references/dispatch-and-handover.md](references/dispatch-and-handover.md)
- When a round of experiments is done and you explain the results to the user: [references/explaining-results.md](references/explaining-results.md). It is one way of doing it, not a template. Requirements on the writing itself are in `gewu-write`.
- Full cases with numbers, not needed every time: [references/examples.md](references/examples.md)
