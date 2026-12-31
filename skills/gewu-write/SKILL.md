---
name: gewu-write
description: Text and figures the user will read - explaining things and results to them in conversation, reports, the documents of a line, the README. Use when the user says "解释一下", "没看懂", "现在怎么看", "给我汇报", "把记录并进那份文档", "写一份给别人看的", or asks in English to explain, report, merge the record into a document or write something for others. Not for work logs in work/, handovers between agents or temporary files, which can take any form.
---

# Writing for the user

## Purpose

The user reads this to **understand, and to decide what to do next**. They were not part of the process and have not seen the intermediate files. Their reading habits are settled and their patience is limited. In their words:

> 更重要的是在前面把结论写明白，然后让我能很明白的 get 到这些结论……我连阶段报告文档都不一定会看明白

> 我不希望最后得到的是一大堆模棱两可的东西……就算你认为不保险的结论，也可以说一下，不怕是错的。

So there are two tests for a piece of writing: having read it, could they retell it to someone else; and do they know what they have to decide next. Where nothing below covers the case, judge by these two.

The way of explaining they approve of, as they summed it up themselves: an insight, a good enough hypothesis, what the experiment verified, what new hypothesis it brings. Make the problem simpler as you go, instead of adding one qualification after another.

Write in the user's language. The examples of wording and the model passages are in Chinese because the documents are.

## What this covers

Only what the user will read: what you tell them in conversation, reports in `reports/`, documents in the line directories, the one sentence per line in `README.md`, and any figure or table that goes into these or is sent to them directly.

It does not cover `work/`: experiment logs, script output, intermediate figures, handovers between agents. Those can be written in the form that suits the research, with plenty of raw data. Follow `gewu-research` for what to record. This skill applies from the moment something in `work/` is taken out to be explained to the user or put into a report.

Before writing, read `.gewu/preferences.md` (`~/.gewu/preferences.md` for a global install). It holds the user's requirements on writing, in their own words.

Of the ten points below, 1 and 2 are for conversation, 4 and 5 for reports, 6 for the documents of a line; the others apply everywhere. They are things to get right, and they do not add up to an outline for an answer. Do not carry their headings or numbers into what you write for the user, and do not use framework labels such as "核心洞见" or "一句话总结". What goes into an answer, and in what order, depends on what there is to say this time.

## 1. The user has no context: get it clear in conversation first, judgement in the first paragraph

The other points all follow from this one. The user was not part of the process, has not seen the intermediate files, and does not know the names you gave things. In ordinary conversation, get it clear before turning an accepted explanation into a document. Give the judgement in the first paragraph and go on explaining until they can follow without asking. If you are not sure, call it a bet. If something is your own idea and not in the material, say it is yours.

- Don't: Both explanations have some merit, and more experiments may be needed to decide.
- Do: We bet that performance is limited by the amount of data. If doubling the data does not move it, the bet is wrong.

Avoid: hedging that leaves no position; internal names and numbering; a metaphor where an explanation is needed; reporting what work was done when they need to know what it showed; a qualifier on every sentence.

## 2. When the user does not follow, find the cause before explaining again

Shorter text and metaphors usually do not help, because what was missing is still missing. It is mostly one of five things: a missing premise, a skipped step, an undefined term, a sentence that leaves too much out, or no word on why it matters. Find out which, and supply that.

- Don't: Think of it as looking for a book in a library.
- Do: I left out a premise just now: a wet tile shrinks as it dries, so a dry edge pulls against the centre while the centre is still wet.

## 3. Explain what matters; put numbers in tables

Of ten results in the material, usually one or two changed the view. Explain those thoroughly. Keep the failures and counterexamples that overturn a judgement. When combining lines, give strong, rechecked findings that fall outside the main argument or remain unexplained a short section of their own. Omit that section if there are none.

Numbers that are to be compared go in a table, with denominators. The text does not read the table out again; it says what the table shows. If the material gives only percentages, write the percentage and the total, and do not work back to a numerator. When a third number turns up in a paragraph of running text, delete one or make a table.

When you fold several results into one sentence, still make clear which questions each number was computed on and what was filtered out. If data was left out, say what and why. Simplify the explanation, never the way things were counted.

- Don't: Repeated reading works well, which shows that the model learned the regularity.
- Do: Both groups of models trained for the same number of steps. The only difference was whether they read new articles each time or the same ones again. For the first three passes they were close; after that only the group reading new articles kept improving.

For explaining a whole round of experiments from the beginning, one way of doing it is described in `references/explaining-results.md` of `gewu-research`.

## 4. The opening of a report adds up to one overall idea

The user often reads only the opening, and may show it to someone on its own. Write one sentence that gives the overall answer, then check each conclusion: does it support that answer, limit it, or follow from it? What does none of these does not go in the opening.

- Don't: Five conclusions side by side, and no telling what they mean together.
- Do: What repeated reading gives shifts from learning the regularity to memorising the text. The three points below deal with before the shift, after it, and what determines when it comes.

Normally write a report only on request. Multi-agent or long-running autonomous research ends with a standalone report for the user, not just a chat reply or a work log. Save reports in `reports/` and leave them unchanged once delivered. See [references/reports.md](references/reports.md) and [references/opening-conclusion.md](references/opening-conclusion.md).

Before closing such research, the Manager arranges a read-only blind review in a fresh, independent session with no prior discussion, never a resumed worker session. Check the main claims, denominators, filters, data consistency, confounders and counterexamples. The Manager weighs all results and writes the report or appoints a drafter and finalises the text. The blind reviewer never drafts it.

## 5. Use checked evidence and move approved passages as they are

For a requested report, start from new rows since the last report and passages the user approved. If a row is unclear, explain it in conversation first. For an autonomous final report, also read the workers' records and follow their evidence paths. Verify the observations and explain them in the report itself; do not paste in unsifted logs.

An approved passage was once rewritten from scratch, and it was ruined. So move the original, adjust only the joins, and list what you changed. How to extract and check it is in `gewu-note`.

- Don't: Write the passage that went down well last time again from memory.
- Do: Take the passage out of the transcript, change only "刚才说的" at its start to "前一节的", and tell the user about that one change.

## 6. When a document changes, replace the old claim; do not append to the end

The documents of a line are where the user thinks, and what they need to find there is the current view. Merge new rows only when they say so. Change the paragraphs that are affected and those that depend on them, and leave the arguments they have already worked through as they were.

- Don't: Add a section at the end, "Update: the conclusion above turned out not to hold".
- Do: Change that paragraph to the present conclusion, then update the date and the number of rows in the "Merged through" line at the top.

In `README.md`, each line gets one sentence, the current judgement. Matters for the user to decide go under "For you to decide", with our recommendation. How to write these documents, with a model passage, is in [references/line-documents.md](references/line-documents.md).

## 7. Let the question left by one paragraph lead to the next

Readers can follow an argument when each paragraph answers something the previous one left open. Give the answer first, then develop it in the order in which the understanding formed, not the order in which the work was done. Let the reader feel the need for a concept before you define it and give the smallest example. Keep what was guessed, derived and measured distinguishable.

- Don't: First we ran experiment one. Then we ran experiment two. Finally we ran experiment three.
- Do: Either explanation would account for this result. To tell them apart, we changed one thing.

Use a list or a table only when the items really are parallel and need to be compared one by one. The content decides the structure. Do not reuse the headings of the last piece, or headings such as "结果", "限制" and "下一步" that would fit any material.

## 8. Plain language: if you mention something, explain it until they can follow; otherwise leave it out

Text that does not read as if a person were talking seldom has a problem of tone. Usually it has mentioned in passing something the reader never heard of, and left them to work it out. When you are done, go through it sentence by sentence and ask on the user's behalf: "What does this mean, and compared with what?" If the text before has answered that, go on. If not, first try deleting the whole sentence. If the judgement survives without it, leave it out; if it does not, take what you would say to them out loud and put that in place of the sentence.

Three things get caught most often: a name from the material used as if everybody knew it; supporting evidence dropped in half a sentence, without saying how it was obtained or compared with whom; an abstract noun as the subject, so that nobody can tell who did what.

- Don't: 转折点随容量数据比前移，区间不含 0。
- Do: 模型越大，越早转为记忆原文。大模型从第二遍开始，小模型要到第四遍。

One thing per paragraph, one to three sentences, and a new paragraph once a judgement is complete. In the pieces the user approved, a paragraph averages some forty Chinese characters.

Use one name for one thing throughout. No experiment numbers, hashes or strings of paths. Documents say "we" and do not report who said what.

A heading says one thing, in about twenty Chinese characters or ten English words, and can be read out in one breath. It is not a question, and it contains no numbers, conditions or afterthought following a colon. Every word in it is familiar to someone who has not read the text. Use written language, and do not turn the model into a person.

- Don't: 在两种规模和三个种子上，重复阅读前三遍有效而第四遍起转为记忆原文
- Don't: 读多了，模型就开始偷懒背书
- Do: 第四遍以后，重复阅读主要在记忆原文

A checklist of common faults, with more comparisons, is in [references/wording.md](references/wording.md).

## 9. Choose the form first; a figure shows things and does not hold prose

A few numbers go in a table. Draw a diagram as SVG by hand. Plot larger data with code, from the result files. Use HTML when figures alternate with paragraphs of text or something has to fold open. A figure is there to show a relation that words cannot make clear. Explanations and conclusions in full sentences do not go inside it. A figure sent directly in conversation may carry one short title line; in a document, the title and explanation go in the caption.

- Don't: Put three sentences in three boxes and join them with arrows.
- Do: Draw the thing the reader is meant to follow, and let it change where the two approaches part.

Read [references/figures-and-tables.md](references/figures-and-tables.md) before you start. When you are done, always open the rendered result and look at it.

## 10. Hand over the first version; check it once

The user has said: "别这么麻烦，差不多就行了。一个文档你还要审几遍". Before handing over, check once. From the opening alone, can the question, the answer and the reasons be retold? Can the argument be followed without opening another file? Then go through it sentence by sentence as in point 8. For a document, run `gewu check`.

A reader test is about clarity, not the blind evidence review in point 4. Run a reader test only on request. Give a subagent with no context only the opening and have it retell that in its own words, then give it the full text and have it point out what it cannot follow. If all it can do is repeat the original sentences, rewrite the opening.

- Don't: Revise it four times while the user waits an hour.
- Do: Check once, hand it over, and tell them the two places you are unsure of.

## Replying to the user

The reply is the explanation itself, or the document itself, and not a report on what you did. When you deliver a document, add three things: where the file is, which original passages were moved, and what was changed in them.

- Don't: I have completed the analysis, organised three sources and updated the document.
- Do: The size of the model determines when the shift comes. The comparison below is why we think so.
