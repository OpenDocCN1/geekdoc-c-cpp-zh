
![](img/b30cee89e6bb5e1b38816376a8ca7aa5_40_0.png)

FIGURE 1.23 Example formulas involving built-in functions.

Many formulas involve simple arithmetic calculations. Figure 1.23 shows two examples. The first is a numerical calculation of the Golden Ratio. It makes use of the SQRT function, encloses the numerator in parentheses, and employs the subtraction (-) and division (/) arithmetic operators. The second formula is for the volume of a right circular cylinder of radius r and height h. The PI function is used along with the multiplication (*) and exponentiation (^) operators. This formula references values for r and h that are stored in nearby cells.

The different arithmetic operators are listed in Table 1.2 in order from highest to lowest precedence. Notice that there is a distinction between negation and subtraction. The former applied to a single numerical quantity, while the latter requires two. Also, for most other programming languages and software packages, including Excel's VBA, exponentiation has a higher priority than negation.

The general procedure that Excel uses to evaluate a formula is to proceed from left to right. However, functions are evaluated first, and parentheses are used to force a particular order of evaluation. If we want to enter an Excel formula to evaluate

\(\frac{14 - \sqrt{8}}{1 + \frac{1}{6.4}}\)

TABLE 1.2 Arithmetic Operators

| Operator | Description |
| :--- | :--- |
| - | unary minus, negation |
| ^ | exponentiation |
| *, / | multiply, divide |
| +, - | add, subtract |

the following would be incorrect:

```
14-SQRT(8)/1+1/6.4
```

because the order of evaluation would be

- SQRT(8) <=> result1
- result1/1 <=> result2
- 1/6.4 <=> result3
- 14-result2 <=> result4
- result3 + result4 <=> final result

where the final result would be 11.3278, which is clearly wrong. A corrected version is

```
(14-SQRT(8))/(1+1/6.4)
```

which yields the correct result of 9.6619.

The next consideration is what happens when cells containing formulas are moved/copied or cells referenced by formulas are moved. Figure 1.24 illustrates what happens when the r and h value cells in the second formula in Figure 1.23 are shifted one column to the right and what happens when the formula is either

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_41_0.png)

FIGURE 1.24 Examples of moving and copying cells.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_42_0.png)

FIGURE 1.25 Copying a formula down to carry out a case study.

moved or copied down one cell. In the first example in Figure 1.24, the two cells containing the r and h values are moved one column to the right. The cell references in the formula automatically follow this move with the formula now referencing column F. The second example leaves the r and h cells in place but moves the V formula down one cell. Nothing changes with the correct cell references in the formula.

The third example in Figure 1.24 illustrates what happens when the formula in cell E5 is copied down to cell E6. The cell references in the formula also move down one cell. This causes a zero result because the formula now contains cell E4, which is zero. The important takeaway here is that, when a formula is copied, its cell addresses shift, tracking the copy. This is called a relative copy because the referenced cells travel with the cell being copied.

A way that relative copies are typically used is to compute a case study of a formula for a set of different input values. This is shown in Figure 1.25. First, the volume formula is entered in cell I3, referring to r and h values in cells G3 and H3, respectively. Then, an “autofill” is created by double-clicking the fill handle (solid +). This copies the formula down adjacent to the values for the four other cases, and the corresponding volumes, V, are computed and displayed.

We’ll introduce further features of cell addressing and naming cells in Chapter 3.

## 1.5 FORMATTING THE SPREADSHEET

It is common for spreadsheets that have extensive formatting to make them appear attractive. Creating these takes significant time and effort. Our emphasis in this text is on the day-to-day problem solving carried out by engineers and scientists. Generally, there is not enough time to invest in the cosmetic appearance of the spreadsheets we create. However, a few elementary formatting features can be added quickly to a spreadsheet to make it more readable for you and other users. We endeavor to introduce these here.

First, let’s concentrate on the contents of the cell. A problem with Excel’s default display of numerical results is that too many digits often appear. These clutter the spreadsheet, hinder readability, and misrepresent the number of significant figures. There are two common ways to adjust the number of digits displayed. These are illustrated in Figure 1.26. The quickest technique is clicking the Decrease Decimal command in the Number group on the Home Ribbon.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_43_0.png)

FIGURE 1.26 Techniques to decrease the number of decimal digits displayed.

As the Format Cells dialog in the lower right of Figure 1.26 shows, the Category of the display can be changed. Often, it is preferred to use the Scientific category and display an exponent. Given the E format, the number of decimal digits displayed can still be adjusted using the Decrease Decimal (or Increase Decimal) commands.

Changing to or adjusting other formats, such as Currency, Date, Time, Fraction, and Percentage, is available via the Format Cells Number tab. There are also quick commands for currency, percentage, and comma styles in the Number group on the Home Ribbon.

We often want to change the alignment of numeric or other displays in cells. Numbers are right-justified, and text is left-justified by default. Options for changing the alignment are available in the Alignment group on the Home Ribbon. One cosmetic change is to move the numeric display away from the right boundary of the cell by one or more indentations. This is shown in Figure 1.27. Notice that the right indent has been applied to three cells with one command.

Other alignment changes might be to move text entries away from the left border of the cell. Also, of course, you can quickly center or move cell entries from one border to another with the buttons in the Alignment group.

Another formatting need that arises frequently has to do with column headings. First, they are often too wide for the column width appropriate to the table entries below. Second, we may want a heading across more than one column. The changes required for both these are illustrated in Figure 1.28. There is a Wrap text command in the Alignment group on the Home Ribbon, but it doesn’t provide the

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_44_0.png)

FIGURE 1.27 Two methods to set right indent equal to one.

options available on the Format Cells dialog window. By centering horizontally and vertically and checking Wrap text, a decent heading is produced and can be formatted further, as illustrated, if needed. You note that the height of the row is adjusted automatically to accommodate the heading. A table heading can be distributed across the columns of the table with the Merge & Center command. This is shown in the lower part of the figure.

Adding borders to cells is common. This can be accomplished with the Apply Borders drop-down command in the Font group of the Home Ribbon. Figure 1.29 shows how All Borders are added to the table of Figure 1.28, and then a Bottom Double Border is added to separate the headings for the table content. This is typical formatting for a table with headings.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_44_1.png)

FIGURE 1.28 Formatting column and table headings.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_45_0.png)

FIGURE 1.29 Adding borders to a table.

We often see the use of color on spreadsheets that are going to be used by others. It is easy to go overboard with color and spend too much time adding it. If spreadsheets are to be included in other documentation that will be printed in black and white (such as this text), color will only appear as shades of gray. When engineers and scientists prepare spreadsheets for others to use as tools, they often use a background (or fill) color, such as pale green or blue, for cells employed for user entry. Figure 1.30 illustrates the application of color to the table in Figure 1.29. First, the cell or cells are selected. Then, the Fill Color dropdown in the Font group on the Home Ribbon is displayed. From there, one of the Theme Colors is chosen, or, if those are not acceptable, many more colors are available via the More Colors... choice.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_45_1.png)

FIGURE 1.30 Setting the background color of input cells and protecting the rest of the worksheet.
