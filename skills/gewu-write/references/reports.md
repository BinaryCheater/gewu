# Writing a report

The user was not part of the process and has not seen the intermediate files. A report takes them along the key steps of the thinking again; it does not recount the work. What we used to think, why this experiment could test it, what we saw, what that made us give up or confirm, and what new hypothesis came out of it.

For multi-agent or long-running autonomous research, the Manager considers all lines and the independent blind review, then writes a standalone document in `reports/`. The Manager may assign a draft to someone other than the reviewer, but always decides the final wording.

## The opening

First make the question and the overall answer clear, following [opening-conclusion.md](opening-conclusion.md). Then give this table, with its headings in the user's language:

| What we used to think | The result that says most | What we think now |
|---|---|---|
| 只要干得慢，瓷砖就不容易裂 | 关掉风扇，干燥时间翻倍，开裂比例不变，两组都是 12/20 | 只看整块瓷砖多久干透，解释不了开裂。 |
| 必须把整块瓷砖都遮住 | 只挡住边缘时开裂 3/20，整块遮住时开裂 4/20 | 先试只挡边缘，整块遮住没有显示出额外好处。 |

These examples are invented. The table lets readers see which ideas changed, and on what evidence. Each row comes from one or more recorded changes. If the same idea changed several times, give only the first and the present version; do not turn it into a timeline.

After the table, one sentence gives the approach or judgement that the evidence now supports best.

## Developing it in units

Each row of the table becomes a unit that covers four things: what we have understood; a good enough hypothesis that follows from it; how the experiment tested that, and what we saw; what new hypothesis it brings. Write connected paragraphs without fixed subheadings, and vary how the units are written. Do not open every unit with a prediction of the form "如果……应当……", and do not close every unit with a bet and what would overturn it. Use each once in the whole report, where it matters most.

Describe an experiment so that readers can rebuild it in their heads: what data was used, which groups were compared, the one thing they differed in, what result would count for and what against. Of a document that lacked this the user said: "我不知道这个实验是怎么做的". The full settings, code version and instructions for rerunning go in an appendix or behind a link.

Keep the problem simple. Explain the simplest case first, without a qualification on every sentence. Detours, reruns and attempts that told us nothing can stay out. Failures and contrary results that changed a judgement have to be there.

The heading of a unit states what it found, e.g. "前三遍学到规律，之后主要在记忆原文", not "实验二的结果".

If there is one key experiment, explain it thoroughly; if there are several independent pieces of evidence, they can stand side by side. Do not force every experiment into "purpose, method, result, conclusion".

## Findings outside the main argument

When combining lines, check the surprises the workers flagged. If a strong effect survives rechecking but stands apart from the main argument or still lacks an explanation, keep it in a short section such as “主线之外的强发现与未解反常”. Give the observation as measured, its comparison, denominator and a link to the evidence. Say what remains unexplained and let the reader judge. Do not drop it for a smoother story or invent an explanation. If nothing qualifies, omit the section.

## The end

Say what is still uncertain and which side we are betting on, which check is most worth doing next, and where its different outcomes would lead us.

## Length

Keep the opening table to a handful of judgements. If the report runs long, cut minor units before compressing sentences; keep decisive counterexamples and checked anomalies.

## Model passage: the join between two units

The content is invented.

> ### 前三遍学到规律，之后主要在记忆原文
>
> 重复阅读带来的进步，可能来自规律，也可能来自记忆。两者都会降低训练损失，只看训练曲线无法区分。因此我们固定总步数，让一组模型反复阅读同一批文章，另一组每次阅读新文章，其余条件完全相同。如果重复阅读学到的主要是规律，两组预测陌生文章的能力应当接近。
>
> 前三遍确实接近。从第四遍开始，重复组预测旧文章继续变准，预测陌生文章却停滞了。后期的进步因此主要来自记忆。
>
> 但这还不能说明“三遍”是普遍的界限。于是下一个问题是，转折由阅读遍数决定，还是由模型容量与数据量的比例决定。我们押后者：如果是真的，换一个更大的模型，转折应当提前。
