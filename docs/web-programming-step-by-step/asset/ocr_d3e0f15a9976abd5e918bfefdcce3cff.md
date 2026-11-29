![](bbox=[0.05, 0.04, 0.95, 0.13])

# Example 4.28 Multi-column layout

It's important to note that any content to follow these columns should clear the previously set float. If this is not done, the following content tries to flow around the floating columns, which usually produces the wrong appearance. If Example 4.28's code had no clear attribute set on the last paragraph, it would have the appearance shown in Figure 4.11. The final paragraph actually appears to the left of the column divs, which is likely not the appearance intended. Interestingly the para graph's yellow background also bleeds through into the divs. To avoid this we could explicitly give the column divs a background-color of white.

![](bbox=[0.05, 0.31, 0.95, 0.41])

# Figure 4.11 Multi-column layout without clear

Sometimes you don't need as fine-grained control over the breaks between the columns and simply want an area of text to flow into multiple columns. For such cases, CSS3 has added a set of nifty properties that allow you to give a particular element a multi-column layout.

| CSS property | Description | Values |
|---|---|---|
| column-count | number of columns to use | an integer |
| column-fill | how to choose columns' sizes | balance (default), auto |
| column-gap | space between columns | a size (px, pt, %, em) |
| column-rule | vertical line between columns | a width, style, and color (like a border) |
| column-span | lets element span many columns | 1 (default) or all |
| column-width | width of each column | a size (px, pt, %, em) |

Example 4.29 demonstrates a basic three-column layout with 40px gap and a dotted border between the columns. The browser decides where to split the columns rather than having to split the div ourselves into smaller divs.