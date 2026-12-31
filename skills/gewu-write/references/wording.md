# Wording

When a piece is written, go through the checklist item by item, then use the comparisons to see how to fix what you found. The examples are in Chinese because that is what the user reads. In another language, look for the same fault and not for the same words.

## Checklist: signs of machine prose

The numbers are fixed. If an item is removed, leave its number empty, so that references elsewhere still hold.

1. A question as a heading. "规模为什么重要？" becomes "规模对学习速度的影响".
2. Opening with a metaphor, or running one through the whole piece. "模型像一个赶考的学生。" Write what the model did.
3. "Not X but Y". "问题不是数据，而是表征。" becomes "问题在表征。"
4. Padding to a list of three. "更快、更稳、更强。" Keep the one you have grounds for.
5. Closing on a slogan. "让研究真正走得更远。" Delete it, or write what to do next.
6. A bold label that repeats its own line. "**速度更快**：速度提高了一成。" Remove the label.
7. Announcing what comes next. "下面我们来看实验结果。" Delete it and give the result.
8. Framework labels. "核心洞见", "一句话总结". Put the sentence itself there.
9. Opening with praise or agreement. "这个问题问得非常好。" Delete it and answer.
10. Several qualifiers stacked in one sentence. "在一定程度上可能有助于提高。" becomes "我们押注它能提高".
11. Experiment numbers and internal code names. "R12 优于 R9。" Say what the two groups differ in.
12. Over-compressed phrases and coined words. "压不压，看共用多少。" Put back the subject and what is being compared.
13. Inflating the significance. "这标志着一个重要的转折。" Write which practice it changes.
14. Several names for one thing. "挡板" in one sentence, "防风罩" in the next. Choose one and keep it.
15. A word of degree in place of a number. "效果显著提升。" becomes "损失降低约百分之四".

## Comparisons

On the left, wording to avoid; on the right, how to change it. The point is to see where the problem lies, not to replace these particular sentences. The content only illustrates. It is not a research finding and must not be cited.

**Too much left out for the reader to fill in**

| Avoid | Change to |
|---|---|
| 压不压，看共用多少。 | 两类样本共用的参数越多，常见样本的更新对罕见样本的干扰越大。 |
| 各位置一样强。 | 风扇开启后，架子上各处的风速相同。 |
| 重复有效，但有上限。 | 前三遍重复阅读与阅读新文章效果接近，之后不再提高对陌生文章的预测。 |

**Shorthand that was never explained**

| Avoid | Change to |
|---|---|
| 常驻部分不起作用。 | 风扇一直开着，瓷砖也没有干得更快。 |
| 毕业的簇会被搬走。 | 某一组样本的误差低于阈值后，由单独的一组参数处理，不再占用共用参数。 |
| R12 优于 R9，支持 H2。 | 只增加数据量、其余条件不变时损失下降，说明瓶颈在数据而不在容量。 |
| 这与前文的工具二相同。 | 这里同样利用了梯度只沿输入方向更新这一性质。 |

**The wrong tone**

| Avoid | Change to |
|---|---|
| 一把钥匙放在木箱里，故事由此开始。 | 本文讨论模型怎样根据前文更新物体的位置。 |
| 这不是数据的问题，而是表征的问题。 | 主要原因在表征：更换数据后，差距没有变化。 |
| 模型像学生一样挑食。 | 模型在已掌握的位置上梯度很小，继续训练几乎不改变参数。 |
| 真正的瓶颈终于浮出水面。 | 烘箱一次只能放两盘，限制了每天能做多少试验。 |

**Wording that does not match the evidence**

| Avoid | Change to |
|---|---|
| 损失下降，证明模型学会了规律。 | 损失下降。可能是学会了规律，也可能是记住了样本；在未见过的组合上测试可以区分。 |
| A 为 2.31，B 为 2.27，C 为 2.30。 | 三种方法中只有 B 的改善超过随机种子的波动，暂不能认为 C 有效。 |
| 效果显著提升。 | 验证损失降低约百分之四，三个随机种子方向一致。 |

**Headings that do not help**

| Avoid | Change to |
|---|---|
| 实验结果与分析 | 重复三遍以后，验证损失不再降低 |
| 为啥大模型更吃这套 | 该目标在大模型上收益更明显的原因 |
| 读、非线性、写 | 前馈层如何根据输入决定写回的内容 |

**Written for ourselves, not for the reader**

| Avoid | Change to |
|---|---|
| 本轮完成十二组实验，修复三个问题。 | 蒸馏的收益主要来自教师给出的概率分布，而不是更多的训练步数。 |
| 按照用户的要求，这里改用新口径。 | 本文的频率均指特征激活的样本比例。 |
| 详见上一份报告。 | 此前的实验表明，调换托盘位置后干燥时间不变，因此这里不再区分上下层（链接）。 |
