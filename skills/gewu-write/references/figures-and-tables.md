# Figures and tables

Figures and tables let the reader see a relation that would be laborious to explain in words. Before you start, decide which sentence the reader should come away with. If you cannot say it, you do not need the figure.

## Which one

Go down the list and stop at the first that fits:

- Only a few sentences in sequence: write them as text, draw nothing.
- A few numbers per group, or two factors that are each on or off: a Markdown table.
- Structure, a process, or what reads what: an SVG diagram drawn by hand.
- A trend, a distribution, a large field of values: plot it with code from the result files, deliver SVG or PNG, and keep the script with it. If points and lines are being copied in one by one, it should not have been drawn by hand.
- A figure that has to be read together with paragraphs of text, details that should open on a click, or a table with long sentences that wrap and one row that has to stand out: HTML. For a single figure deliver the SVG; a web page around it adds nothing.

## Tables

- Column names say what is compared, e.g. "开裂的瓷砖占比" or "干燥时间". No experiment numbers or abbreviations.
- Numbers carry a denominator or a unit: 3/20, or 6 小时. If the denominator is the same throughout, one sentence before the table can state it.
- Put the number the reader should look at in bold, one or two in a table.
- Order the rows the way the reader will compare them, with the baseline first or last.
- One number or one short judgement per cell. If a cell has to state cause and effect, make it running text.
- One sentence before the table says what is being compared; one sentence after it says what it shows.

## All figures

- Relations are drawn with position, lines, length and fill, not with words. Nowhere use any of these: a sentence in a box with arrows between the boxes; corner labels and oversized numbers; explanations in full sentences and footnotes; icons, gradients, shadows, and posters pieced together from parts.
- A figure sent directly in conversation may have one short title line inside it, and one line of small grey text beside or under the name of each part. A figure that goes into a document and has a caption keeps only the names of its parts and short labels; the title and explanation go in the caption.
- With three or more kinds of mark, give one line of legend below the figure, a phrase for each mark. This holds in both cases.
- Decide what the colours are for before choosing them. List the states in the figure. What does not take part or was skipped is grey. What is compared or selected along the way takes one main colour. The one thing the reader should keep their eye on takes the contrast to it, for example orange against blue. A colour means the same thing wherever it appears, in a dot, a line, a background or a label. Add green and red only when right and wrong have to be shown, and only on very small marks or one short line of text.
- Hue separates kinds; depth shows degree. When the same thing is in different states, keep its shape and change only the fill: grey for not touched, outline for touched and not chosen, solid for chosen. A quantity with an order runs from light to dark. For several kinds side by side with none more important, use neighbouring colours such as blue, teal and violet, and keep the contrast colour for one object.
- The larger the area, the lighter the colour. The background of a region, or a whole block that was selected, is very light. Choose quiet tones, such as steel blue with terracotta, not fully saturated ones. A small mark, such as a dot, a cell, a line or a short label, is much darker than the background, so that it is seen at once without glaring. The figure as a whole is mostly white and grey: grey alone is dull, and colour everywhere is tiring.
- Enclose things only to group them; do not put every item on a card of its own. Parts that are to be compared are drawn in exactly the same way, at the same size and in matching positions, and only the difference changes colour. Row names stand in one column on the left, level with their row, in the colour of the marks they refer to. Do not draw dots or cells that mean nothing.
- Text has two or three levels, set apart by weight and shade: part names bold and slightly larger, labels regular, secondary notes grey. At most three font sizes, close to each other.
- Do not squeeze many small panels into a row. About four columns at most, each legible at page width. Show only the key moments or examples.
- Leave at least 16px between the content and all four edges. The leftmost text and the rightmost box are what usually touch them.
- A label is one phrase at most. What needs a sentence goes in the caption or the text.

## Result figures

A result figure is for comparing. The reader should see at once who is compared with whom and which is better. The approaches and the baselines to be compared go in one figure on the same axes, not in several that readers have to match up themselves. Label the lines directly, with the names used in the text and not with experiment numbers. The axes state what they measure, the unit, and whether higher or lower is better. Write a Chinese axis name horizontally above the vertical axis, not rotated.

With several random seeds, draw the range, so that the reader can judge whether a difference can be trusted. If an axis is truncated or logarithmic, or the data was smoothed, say so in the caption. Draw only what supports the conclusion at hand; other curves go in the appendix.

When the lines are one quantity from small to large, such as model width or amount of data, use one colour from light to dark. When they are unrelated methods, colour only the main one and leave the rest grey.

With a lot of data, also plot with code:

- **Many repeats**: draw each repeat as a very light grey line and the mean as one thick black line. To show a single run, highlight just one and write beside it what case it represents, not its number. Do not give each run its own panel.
- **Per-item scatter**: draw the "no change" line, so that the side a point falls on says whether it got better or worse. Colour only the kind of point that answers the question; leave the rest grey.
- **Heatmap**: one colour from white to dark, and beside the colour bar the quantity, the unit and which way is which. Use two colours only when the quantity can be positive or negative, with zero in the middle. Put the dimension that has an order on the horizontal axis. When values differ enormously, use bins or a logarithm and say so in the caption. No numbers in the cells; mark only the one or two cells the text refers to.

Plotting code has a default look, which has to be removed item by item. Set a font that can show Chinese (with matplotlib on macOS, Hiragino Sans GB) and keep the font sizes uniform. Remove the top and right spines. Write names at the ends of the lines instead of in a boxed legend. Do not use the default ten-colour cycle or rainbow colours. Lay the figure out for a width of 760px (7.6 inches at 100 dpi, font size 9 to 10) and double the dpi on export; do not draw it large and shrink it. Hiragino has no glyph for the minus sign, so switch off `axes.unicode_minus`.

## Diagrams

A diagram explains a structure, a process, a spatial relation or the difference between concepts. Make it a separate SVG file. No layout is prescribed. The same content can be drawn in many ways, so decide by what there is to show this time.

1. Choose one thing for the reader to follow: a record, a token, a piece of work. Draw it in every approach, and show with position, length, fill or lines at which step it changes.
2. Draw things and the relations between them, not the names of steps. With all text covered, it should still be visible where the two approaches part. If covering the text leaves only a few boxes, use text or a table.
3. Draw the main structure first and leave out detail that does not affect understanding. When there are many of a kind, draw all the lines for one example and fade the rest, or the lines blur into each other.
4. Put two things to be compared side by side or one above the other, drawn alike, so that only the difference stands out. If they fit on the same axes, one figure is enough. Split into several only when a state from one step is gone by the next and the reader needs to see the change. When drawing where things go, draw a shared destination once and let the lines meet where they really join.
5. Follow every line from end to end and check the steps it passes through against the source. Arrows always point the way the information flows, from what is read to what reads it; say so in the caption.
6. By default a diagram has no bars for results. When the reader has to match an approach with its result, put that one number at the end of its row or line, and the range, denominator and explanation in the caption; other numbers go in the text or a table. Do not draw as fact something the material does not say. If positions or quantities are only illustrative, say "示意" in the caption.

Keep one name, one symbol and one colour for a concept throughout the document.

## The figure and the text

Where the text refers to a figure, it tells the reader where to look and what can be seen there. The caption says what is drawn and how to read it, so that the figure can be understood on its own. For example:

> **第四遍之后，重复阅读只提高对旧文章的预测。** 横轴为阅读遍数，纵轴为验证损失，越低越好。实线为每次阅读新文章，虚线为反复阅读同一批文章；阴影为三个随机种子的范围。两条线在第三遍后分开。

## When it is drawn

Render it at a width of 760px and look at it: does anything touch the edges, does text overlap or run out of its box, is it still legible when reduced, do arrows and colours agree with the text. Being understood correctly is enough; do not keep polishing the look.
