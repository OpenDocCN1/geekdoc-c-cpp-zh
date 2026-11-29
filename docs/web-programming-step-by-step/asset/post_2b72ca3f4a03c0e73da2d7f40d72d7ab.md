

## Example 2.24 Definition list

<p>Categories of Eaters:</p>
<dl>
<dt>Carnivores</dt>
<dd>Eats meat</dd>
<dt>Vegetarian</dt>
<dd>Does not eat meat</dd>
<dt>Omnivores</dt>
<dd>Eats both plants and animals</dd>
<dt>Hamburgeretarian</dt>
<dd>Eats only hamburgers</dd>
</dl>

- Categories of Eaters:
- Carnivores
- Eats meat
- Vegetarian
- Does not eat meat
- Omnivores
- Eats both plants and animals
- Hamburgeretarian
- Eats only hamburgers

## 2.2.2 Tables

| Element | table | tr | td | th | caption |
|---|---|---|---|---|---|
| Description | Table (block) | Row | Cell (column) | Heading | Table caption |
| Syntax | `<table> <caption>content</caption> <tr><th>column title</th>...</tr> <tr><td>content</td>...</tr> ... <tr><td>content</td>...</tr> </table>` | | | |

## Table 2.4 Tags for HTML tables

The table, tr, and td elements are used to display tabular information. For example, a student's class schedule, a table of facts about countries, results of a survey, or nutritional information about food are all sets of information likely best represented by a table. To create tables in HTML, we begin by declaring the table using the `table` element (a block-level element). Nested in the table element, there is a list of `tr` ("table row") elements representing the rows of the table. Within each `tr` element, there is a list of `td` ("table data") elements that wrap the actual data of each table cell. `td` elements that are all in the same place of each row's `td` list form a column. By default, the content of a `td` element is left-aligned. Example 2.25 shows an HTML table.

Frequently you want to give columns and/or rows in a table titles so that the reader knows what information is in each column and/or row. The th tag is used to create headers for either columns or rows or both. By default, cells created with the th tag are bolded and centered. Example 2.25 labels the columns of the table using the th tag. You also might want to label the table as a whole. To do this, you can use the caption element which goes just after the opening table tag. By default, the content of the caption element is centered above the table. Example 2.25 creates a table with the content of "Nation Information". The table, tr, and td elements are necessary to create a table, but labeling elements (i.e. th and caption) are optional.

```
<table>
<caption>Nation Information</caption>
<tr>
<th>Country</th>
<th>Happiness Rankings</th>
<th>Life Expectancy</th>
<th>GDP per Capita</th>
</tr>
<tr><td>Denmark</td><td>1</td><td>77.8 years</td><td>$34,600</td></tr>
<tr><td>Bahamas</td><td>5</td><td>65.6 years</td><td>$20,200</td></tr>
<tr><td>Bhutan</td><td>8</td><td>55 years</td><td>$1,400</td></tr>
</table>
```

| Country | Happiness Rankings | Life Expectancy | GDP per Capita |
|---|---|---|---|
| Denmark | 1 | 77.8 years | $34,600 |
| Bahamas | 5 | 65.6 years | $20,200 |
| Bhutan | 8 | 55 years | $1,400 |

## Example 2.25 Table

Table cells can span across more than one column or row. The colspan attribute indicates how many columns the cell should occupy and the rowspan attribute indicates how many rows it should occupy. Table 2.5 gives the syntax for the colspan and rowspan attributes and Example 2.26 shows their use to classify countries in terms of continent and level of industrialization (i.e. developed or developing country). When you use a cell with a colspan or rowspan, you should place fewer tds in the affected other rows or columns to account for this. For example, the rows of information about developed countries have only four tds because the th heading above spans down into those rows.

| Element | td, th |
|---|---|
| Description | Table data cell or table header cell (can span multiple rows/columns) |
| Example | `<td rowspan="rows" colspan="columns"> content </td>` |

## Table 2.5 Table cell row/column spans

```
<table border="1">
<caption>Nation Information</caption>
<tr>
<th>Country</th>
<th>Happiness Ranking</th>
<th>Life Expectancy</th>
<th>GDP per Capita</th>
</tr>
<tr>
<th colspan="4">North America</th>
</tr>
<tr>
<td rowspan="2">Developing</td>
<td>Bahamas</td>
<td>5</td>
<td>65.6 years</td>
<td>$20,200</td>
</tr>
<tr>
<td>Canada</td>
<td>8</td>
<td>80.4 years</td>
<td>$38,200</td>
</tr>
<tr>
<td>Developed</td>
<td>United States</td>
<td>17</td>
<td>78.1 years</td>
<td>$45,800</td>
</tr>
</table>
```

| | Country | Happiness Ranking | Life Expectancy | GDP per Capita |
|---|---|---|---|---|
| | North America | | | |
| Developing | Bahamas | 5 | 65.6 years | $20,200 |
| | Canada | 8 | 80.4 years | $38,200 |
| Developed | United States | 17 | 78.1 years | $45,800 |

## Example 2.26 colspan and rowspan Attributes

Example 2.26 uses the border attribute on the table element to show borders around the table. We used the border attribute here to more clearly illustrate how colspan and rowspan work, however, in the next chapter we will explore better ways to style tables with borders, colors, and fonts.

![](img/b9238616310716971170a44e5b96fc70_52_0.png)

The web was originally born for academic purposes that did not demand beautifully laid out web page content. So in the '90s there was no better way to achieve a grid-like layout than tables. As the Internet grew, more web pages were written for the common person who appreciates good layout. In the late '90s the W3C created a language called CSS that is especially for styling and layout of web pages. Yet many poorly written pages still use tables to lay out their content.

Other than the fact that using tables for layout is woefully outdated, there are a number of other reasons to not use tables for layout including speed and inflexibility. Perhaps the most important reason not to use tables for layout is that the table tag comes with a semantic meaning: it means the content inside of it is a table of data. Clearly this is not the case if you are just using the table tag to place content in your web page in a certain visual way.

So rather than being stuck in the last century and laying out your web page using tables, wait until later in this textbook when we will teach you the more powerful way to lay out pages with CSS.

## 2.2.3 Quotations

There are two elements for representing quotations: q (for short inline quotations) and blockquote (for longer block quotations). We'll examine them in the following sections.

### Inline Quotations (q)

| Element | q |
| :--- | :--- |
| Description | Short quotation (inline) |
| Syntax | <q>content</q> |

The q element is an inline element used to denote short quotations that appear within a paragraph, sentence, or phrase. When using the q element, you don't need to put any quotation marks around the content; the browser should display the quotes automatically. Example 2.27 demonstrates the q element.

```
`<p>
Quoth the Raven, <q>Nevermore.</q>
</p>`
```

Quoth the Raven, “Nevermore.”

Example 2.27 Inline quotation

Internet Explorer does not abide by the web standard, and does not render the quotation marks automatically. To get the quotes, you must add them yourself.

### Block Quotations (blockquote)

| Element | blockquote |
| :--- | :--- |
| Description | Long quotation (block) |
| Syntax | <blockquote> content </blockquote> |

The blockquote element is a block-level element used to denote lengthy quotations that make up one or more complete paragraphs, or are otherwise not suitable to include inline. A blockquote element is not automatically rendered with quotation marks, but instead is normally rendered as indented text. Example 2.28 demonstrates the blockquote element.

Any content placed into a blockquote element must be nested inside a block-level element, such as a paragraph or heading. In other words, the following is not legal HTML code:

```
`<blockquote>
hello
</blockquote>`
```

```
<p>
On June 12th, 1987 Ronald Reagan challenged
Mikhail Gorbachev to tear down the Berlin Wall,
</p>
```

```
<blockquote>
<p>
General Secretary Gorbachev, if you seek peace, if
you seek prosperity for the Soviet Union and Eastern
Europe, if you seek liberalization: Come here to
this gate! Mr. Gorbachev, open this gate!
Mr. Gorbachev, tear down this wall!
</p>
</blockquote>
```

On June 12th, 1987 Ronald Reagan challenged Mikhail Gorbachev to tear down the Berlin Wall. General Secretary Gorbachev: if you seek peace, if you seek prosperity for the Soviet Union and Eastern Europe; if you seek liberalization: Come here to this gate! Mr. Gorbachev: open this gate! Mr. Gorbachev: tear down this wall!

## Example 2.28 Block quotation

Many newbie web programmers use the blockquote element as a means to indent text. But remember that HTML tags should be chosen based on what their content actually is and not on how you want the content to appear (that is the job of CSS, which we'll learn soon). If you are using blockquote to indent text that is not a quotation, you're using the tag improperly. In the next chapter we will see how to use CSS margin properties to indent.

![](img/b9238616310716971170a44e5b96fc70_54_0.png)

**Don't Be a Newb**
Don't use blockquote to indent text

## 2.2.4 Pre-Formatted Text

You might have wondered, how would I write a web page about writing web pages? If your page mentions the p tag and you write <p> in your HTML document, it would start a new paragraph, rather than actually showing the text <p> on the page. Also, if you showed a long piece of source code that spans several lines, the browser would mangle its formatting, since the browser collapses all whitespace into a single space. In the following sections we'll talk about some elements and entities that are useful for displaying special characters and source code.

## Character Entity References

Normally to display a character on your web page, you just have to type it on your keyboard. However there are many characters and symbols that may not be on your keyboard; you can use a special symbol called a _character entity reference_ in your page to display one of these characters. Some characters displayed by character entity references include:

**entity reference**
A special sequence used to represent complex characters in a web page such as ™ or €.

- Letters with accents or other decorations (e.g., ñ, õ, å)
- Punctuation characters (e.g., ç, $, ¢)
- Currency characters (e.g., £, €, ¥)
- Mathematical symbols (e.g., Σ, ∫, f, ∞)
- Shapes and arrows (e.g., ★, ↑, ↓)

