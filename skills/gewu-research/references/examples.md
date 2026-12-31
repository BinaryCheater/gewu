# Cases behind the advice

The numbers refer to sections of `SKILL.md`. The tile experiments and dispatch briefs are fictional illustrations, not evidence.

## 1. Conjectures

| | Text | After reading it |
|---|---|---|
| Don't | In this batch of square tiles, edge shields reduced cracking. Other shapes were not tested. | correct, but no reason to choose one test over another |
| Do | A tile may crack when its edges dry and shrink while the centre is still wet. If so, shielding the edges should help most when the centre takes longest to dry. | measure the drying times separately and try tiles of different widths |

Does the conjecture predict something in a different setting? Would we do anything differently if it were true? Could it explain several oddities that seemed unrelated? Replace a conjecture that survives only by adding one "unless" after another.

## 2. Rivals and the cheapest explanation

- If a defect detector rarely misses a cracked tile, first check whether all the defective tiles were photographed against the same background. Crop out the tile and test the background alone.
- [Tests on eleven language models](https://arxiv.org/abs/2604.02485) found that they tend to look only for evidence that supports them. When explicitly told to consider counterexamples, they found the true rule 56% of the time on average, up from 42%.

## 3. The next step

Before making a new batch, look at the old photographs. If the cracks were already visible before drying began, no change to the drying process will prevent those cracks.

The user on task lists: "不要写成严格的任务列表，因为研究过程中问题会自动引出问题".

## 4. Expectations

Before: "If slower drying prevents cracks, switching off the fan should help. If drying takes longer but the same fraction cracks, look beyond total time."

After: drying took twice as long and 12/20 tiles cracked in each group. Without the first note it would be easy to claim we had expected that all along.

## 5. Probe or confirm

| | Probe | Confirm |
|---|---|---|
| The question | which explanation looks more like the truth, and is there a better one | does this explanation actually hold |
| The experiment | small, quick, cheap | criteria fixed in advance, enough repeats, the strongest baseline, an independent check |
| Not wasted if | the conjecture changed, or an oddity turned up that nobody can explain | we have an answer we can rely on |
| Used for | the great majority of experiments | the few conjectures that survived and deserve the investment |

Before paying for a new drying room, repeat the comparison on several batches and have someone who cannot see the treatment labels count the cracks.

On length, the user has said: "能看出趋势就行，也不用训很长，希望分钟级到十几分钟就能迭代一轮".

## 6. Every repeat

In a separate trial, two trays traded places between batches. Compare cracks within each batch before pooling them:

| Tray | First batch | Second batch | Third batch | Total |
|---|---:|---:|---:|---:|
| Solid | 9/15 | 7/15 | 2/15 | 18/45 |
| Mesh | 2/15 | 4/15 | 6/15 | 12/45 |

Mesh looked better overall, but the last batch went the other way. Keep the photographs and the tray positions so someone can investigate that reversal.

## 7. Rows

| What was seen | The conjecture became |
|---|---|
| Start | Drying too fast causes cracks. |
| Switching off the fan doubled the time but did not reduce cracking. | Total drying time alone cannot explain the cracks. |
| With edge shields the centre and edges dried closer together and fewer tiles cracked. | Uneven shrinkage may be responsible. |
| Thin tiles still cracked even when the edges and centre dried together. | The edge-to-centre difference is not enough. Check the top and bottom faces separately. |

## 9. The user's concepts

When an agent settled an ambiguous concept on its own, the user said: "不要偷换概念……你只能做澄清，不能做自作主张的裁定".

## Two examples of reading papers

**Borrowing a control task to measure the speed of memorisation on its own.** [Song et al. on modular arithmetic](https://arxiv.org/pdf/2605.09724#page=4) use a random-label task of matched complexity to estimate how long memorisation takes. The idea worth borrowing is to strip a control task of any stable regularity and so obtain a separate clock. Its limits come with it: [page 20 of the appendix](https://arxiv.org/pdf/2605.09724#page=20) says that some of the diagnostics are taken from the same validation trajectory as the delay they are meant to explain. If we want to predict early, we may use only what is visible at the time, and have to validate on other training runs.

**Borrowing the other half of a question.** [Johnston et al., two-hop experiments, sections 3.3–3.4](https://arxiv.org/pdf/2502.03490#page=7) change how relations are set up so that a single two-hop answer carries more weight in the total loss. Some small models did not generalise to held-out questions, and the probes did not clearly separate the two solutions either. We could vary what is gained by memorising one answer against what is gained by learning a reusable step. The two papers use different tasks, so they cannot be merged into one scaling law. We checked the relevant passages and have not reproduced them.

## A comparison of ways to dispatch work

- Vague: "You are a top scientist. Be bold and explain which tray is better."
- Specific: "We think ventilation matters. What else could explain the counts? Check the strongest counterexample and say which cheap test would change your mind."

The second brief gives the worker a reason to look beyond the totals without suggesting what to conclude.
