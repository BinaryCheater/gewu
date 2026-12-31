# The documents of a line

Derivations, definitions, designs and views live in the directory of their line. They are referred to again and again, and they change. This is where the user thinks. They read it section by section, and afterwards should be able to retell it in their own words and use its concepts to judge a new question. That makes it closer to lecture notes than to a knowledge base or a collection of conclusions: the reader walks through the argument and arrives at the conclusion, instead of being told it.

## How the argument moves

What makes this work is that each part pushes the next. A section starts from a question that arises naturally, thinks it through in the simplest case, and then looks at what remains when the conditions are relaxed. After a formula, say at once what it means; before a concept, let the reader feel the need for it. At the end of a section the reader should be clear about what has been gained and able to see what is still missing. That gap is where the next section starts.

How much space something gets depends on how hard it is to understand, not on how important it is. Common knowledge of the field gets a clause. Spend more on what is easily confused, counterintuitive or used repeatedly later on, with examples and, where needed, a figure. If an assumption is left out, say so, and say why it does not affect the conclusion here.

Write the opening of the document as described in [opening-conclusion.md](opening-conclusion.md). A longer section closes with a few sentences or a table that sum it up.

## Where the weight lies

- In a **derivation**, on why each step holds: how a mechanism follows from its premises, step by step.
- In **distinguishing concepts**, on differences and counterexamples: what each of several easily confused concepts refers to, and when they can be used interchangeably.
- In **reading other people's material**, on saying in our terms what they mean: what they study, from which premises, what they conclude, and whether it agrees with our view or conflicts with it.
- In **sorting out a question**, on what to keep: which questions a vague one really contains, why each is worth answering, and what an answer would give us.

These are common cases, not categories everything has to fit. If an existing document has room for the content, do not write another, and do not write summaries or reading guides on top.

## Merging the record

At the top of every document, one line says which rows of `record.md` it reflects:

```
Merged through 2026-12-30 (first 16 rows)
```

Write it exactly in this form whatever language the document is in, because `gewu check` reads it. The number of rows tells apart rows added on the same day. When the user says to merge:

1. Read the rows added since that line and find the paragraphs they affect.
2. Rewrite those paragraphs and every paragraph that depends on them. Replace what has been overturned.
3. Update the date and the number of rows at the top, and tell the user which places changed.

Do not append update notes at the end, and do not describe how the view got here step by step; the record is for that. What the user needs to read here is the current view.

## Reorganising

When you reorganise a document, keep the arguments and the reasoning the user has already understood. Move content and add transitions; do not break it up into items or summaries. This comes from a reorganisation that failed. The user said: "文档变成了一大堆碎块……而不是把原来可读性很好的文档变成一堆垃圾".

## Model passage

It shows how an argument moves forward. Different content calls for a different structure, so do not copy how its paragraphs are laid out.

> ### 常见样本会带动罕见样本的输出
>
> 上一节得到，一个样本只沿自己的输入方向改动参数。这似乎意味着，只要两个样本不同，就各学各的。但参数是共用的，需要看清楚一个样本的更新会在另一个样本上造成什么。
>
> 考虑最简单的情形：输出 $y = w^\top x$，两个样本的输入 $x_1$、$x_2$ 都是单位长度，夹角的余弦为 $c$。第一个样本的误差信号为 $g_1$，学习率为 $\eta$。它更新一步后，第二个样本的输出变化为
>
> $$\Delta y_2 = -\eta\, g_1\, c .$$
>
> 也就是说，第二个样本虽然没有参与训练，输出仍然变了，幅度由两个输入的重合程度决定。只有输入正交，即 $c=0$ 时，两者才真正互不影响。
>
> 假设第一个样本出现的次数是第二个的一百倍，$c=0.1$，误差信号大小相近。那么第二个样本每训练一次，其间被带动的总量约为它自身更新的十倍。带动的方向如果与它需要的方向一致，就是帮助；相反，就是干扰。
>
> 所以"罕见样本学得慢"包含两件事：自己的更新次数少，以及被常见样本带偏。前者只与出现次数有关，后者还取决于输入的重合程度和目标是否一致。这里假设误差信号不变，而常见样本学会以后误差会减小，干扰也随之减弱。它究竟只影响早期，还是会影响最终结果，需要看整个训练过程，这是下一节的问题。
