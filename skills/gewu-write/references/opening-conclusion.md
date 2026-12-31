# The conclusion at the opening

Much of the time the user reads only the opening. From that part alone they should know what question this answers, what the answer is, why, and how far it can be relied on. If the opening does not do that, nothing after it will make up for it.

Begin with a sentence or two in everyday written language that make the question clear to someone without context. Then give the overall answer in one sentence. Then take the points one at a time: each starts with a complete judgement, followed at once by a sentence or two on what it means, why it holds, or how it differs from a common misunderstanding. With the judgement alone and no explanation, readers often recognise every word and still do not know what is being said.

Several conclusions have to come together into one overall idea. The user once read a report that listed five, said they were "仍然是比较零碎的结论", and asked that "这些结论形成一个总体的概念". The way to do it is to write the overall answer first, then check whether each point supports it, limits it, or follows from it. If one fits nowhere, either the overall answer is not right yet, or that point does not belong in the opening.

If a term in a conclusion has not been defined, explain it there in passing, or replace it with a direct description. Do not refer to content by experiment name, number or variable. A key relation can be given as a formula, but a sentence that can be understood on its own still has to follow. Concrete examples stay in the body and out of the judgement.

Keep conclusions of different reliability apart: what can be stated outright, what has been ruled out, what is a bet. For a bet, say what would overturn it. Do not weaken every sentence with "可能" or "一定程度上".

The opening should be fit to show to someone else on its own. When it is written, read only the opening and ask whether a reader could retell the matter to another person. If all they could pass on is a few nouns, it is not clear yet.

## Model passage

The content is invented.

> 这篇回答一个问题：数据有限时，反复阅读同一批文章能学到什么，读几遍合适。
>
> **前几遍学到的是语言规律，之后主要是在记忆原文，因此重复阅读不能代替新数据。**
>
> 1. **前三遍与阅读新文章几乎同样有效。** 我们固定训练步数，一组模型反复阅读同一批文章，另一组每次阅读新文章。两组预测陌生文章的能力没有可分辨的差别，说明这时学到的内容可以用于别处。
> 2. **从第四遍开始，进步主要来自记忆。** 重复组预测旧文章越来越准，预测陌生文章却不再进步。只看训练损失，会误以为模型仍在学习。
> 3. **我们押注，模型越大，这个转折来得越早。** 更大的模型记忆能力更强，会更早转向记忆原文。目前只测了一种规模；如果更大的模型仍然在第三遍之后才转折，这个押注就错了。
>
> 以上结论来自一千万参数的模型和一种英文语料，每组三个随机种子。

The three points tell one story: what repeated reading gives shifts from regularity to memory. The first covers the time before the shift, the second the time after it, the third what determines when it comes.

With the same content written like this, no reader can follow:

> 1. 重复有效，但有上限。
> 2. R4 起 gap 变大，记忆主导。
> 3. 规模效应待定。

It leaves out what is being compared, what the judgement rests on and what each sentence means. Only someone who ran the experiments could read it.
