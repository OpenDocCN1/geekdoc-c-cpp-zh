
## LISTING 6.2 Continued

```
<td>48-</td>
<td>.8K</td>
</tr>

<tr>
<td><img src="colorado.gif" alt="Colorado Rockies" /></td>
<td>Colorado Rockies</td>
<td>54</td>
<td>46</td>
<td>.54</td>
</tr>

<tr>
<td><img src="arizona.gif" alt="Arizona Diamondbacks" /></td>
<td>Arizona Diamondbacks</td>
<td>49</td>
<td>58</td>
<td>.59</td>
</tr>

<tr>
<td><img src="sandiego.gif" alt="San Diego Padres" /></td>
<td>San Diego Padres</td>
<td>40</td>
<td>59</td>
<td>.19</td>
</tr>
</table>
</body>
</html>
```

You can see the consistent column widths in Figure 6.2.

FIGURE 6.2 The HTML code in Listing 6.2 creates a table with six rows and five columns, with specific widths used for each column.

![](img/dc3540d1870e97001a88e6a215b15714_120_0.png)

There are two differences between the code from Listing 6.1 and the code used in Listing 6.2. First, an additional column has been added in Listing 6.2; this column does not have a heading, but the `<th></th>` tag pair is still present in the first table row. In rows two through six, this additional column contains an image (the `<img />` tag). The second difference in Listing 6.2 is the addition of a specific width style for each `<th>` element in the first row. The first column is defined as 35px wide, the second 175px wide, and the third, fourth, fifth, and sixth columns are each 25px wide.

Also note that these widths are not repeated in the `<td>` elements in subsequent rows. Technically you must define only the widths in the first row; the remaining rows will follow suit because they are all part of the same table. However, if you used another formatting style (such as a style to change font size or color), that style must be repeated for each element that should have those display properties.

## Alignment and Spanning Within Tables

By default, anything you place inside a table cell is aligned to the left and vertically centered. Figures 6.1 and 6.2 show this default alignment. However, you can align the contents of table cells both horizontally and vertically with the text-align and vertical-align style properties.

You can apply these alignment attributes to any `<tr>`, `<td>`, or `<th>` tag. Alignment attributes assigned to a `<tr>` tag apply to all cells in that row. Depending on the size of your table, you can save yourself a considerable amount of time and effort by applying these attributes at the `<tr>` level and not in each `<td>` or `<th>` tag.

The HTML code in Listing 6.3 uses a combination of text alignment styles to apply a default alignment to a row, but it is overridden in a few individual cells. Figure 6.3 shows the result of the code in Listing 6.3.

Following are some of the more commonly used vertical-align style property values: top, middle, bottom, text-top, text-bottom, and baseline (for text). These property values give you plenty of flexibility in aligning table data vertically.

## LISTING 6.3 Alignment, Cell Spacing, Borders, and Background Colors in Tables

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Things to Fear</title>
</head>
<body>
<h1>Things to Fear</h1>
<table border="2" cellpadding="4" cellspacing="2"
width="100%">
<tr style="background-color:red;color:white">
<th colspan="2">Description</th>
<th>Speed</th>
<th>Weight</th>
</tr>
<tr style="vertical-align:top">
<td><img src="handgun.gif" alt=".38 Special" /></td>
<td style="font-size: 14px;font-weight:bold;">
Thirty-inch barrel</td>
<td style="vertical-align:middle;text-align:center;">.38 Special</td>
<td>Five-inch barrel</td>
<td style="font-size: 14px;">
Thirty rounds in four seconds.</td>
</tr>
<tr style="vertical-align:top">
<td><img src="rhino.gif" alt="Rhinoceros" /></td>
<td style="font-size: 14px;font-weight:bold;">
Hundred-mile-per-hour</td>
<td>Hundred-mile-per-hour</td>
<td style="font-size: 14px;">
Thirty-five miles per hour in bursts.</td>
</tr>
<tr style="vertical-align:top">
<td><img src="axeman.gif" alt="Broad Axe" /></td>
<td style="font-size: 14px;font-weight:bold;">
Thirty-inch blade</td>
<td>Twenty pounds.</td>
<td style="font-size: 14px;">
Thirty miles per hour on impact.</td>
</tr>
</table>
</body>
</html>
```

![](img/dc3540d1870e97001a88e6a215b15714_123_0.png)

FIGURE 6.3 The code in Listing 6.3 shows the use of the colspan attribute and alignment styles.

At the top of Figure 6.3, a single cell (Description) spans two columns. This is accomplished with the colspan attribute in the `<th>` tag for that cell. As you might guess, you can also use the rowspan attribute to create a cell that spans more than one row.

Spanning is the process of forcing a cell to stretch across more than one row or column of a table. The colspan attribute causes a cell to span across multiple columns; rowspan has the same effect on rows.

Additionally, text styles are used in the second cell within the Description column to create bold text that is both vertically aligned to the middle and horizontally aligned to the center of the cell.

There are a few tricks in Listing 6.3 that I haven’t explained yet. You can give an entire table—and each individual row or cell in a table—its own background, distinct from any background you might use on the web page itself. You can do this by placing the background-color or background-image style in the `<table>`, `<tr>`, `<td>`, or `<th>` tag exactly as you would in the `<body>` tag (see Chapter 8, “Working with Colors, Images, and Multimedia”). To give an entire table a yellow background, for example, you would use `<table style="background-color:yellow">` or the equivalent `<table style="background-color:#FFFFF0">`. In Listing 6.3, only the top row has a background color; it uses `<tr style="background-color:red;color:white">` to apply a red background across the cells in that row. Additionally, the color style ensures that the text in that row is white.

> **TIP**
> Keeping the structure of rows and columns organized in your mind can be the most difficult part of creating tables with cells that span multiple columns or rows. The tiniest error can often throw the whole thing into disarray. You’ll save yourself time and frustration by sketching your tables on paper before you start writing the HTML to implement them.

> **NOTE**
> You will often see alternating row colors in a table. For instance, one row might have a grey background and the next row might have a white background. Alternating row colors helps users read the content of your table more clearly, especially if the table is quite large.

**NOTE**
Although the cellpadding and cellspacing attributes are still allowed in XHTML, a CSS equivalent for them exists in the form of the padding and border-spacing style properties.

Similar to the background-color style property is the background-image property (not shown in this example), which is used to set an image for a table background. If you wanted to set the image leaves.gif as the background for a table, you would use `<table style="background-image:url(leaves.gif)">`. Notice that the image file is placed within parentheses and preceded by the url, which indicates that you are describing where the image file is located.

Tweaking tables goes beyond just using style properties. As shown in Listing 6.3, you can control the space around the borders of a table with the `cellpadding` and `cellspacing` attributes. The `cellspacing` attribute sets the amount of space (in pixels) between table borders and between table cells themselves. The `cellpadding` attribute sets the amount of space around the edges of information in the cells, also in pixels. Setting the `cellpadding` value to 0 causes all the information in the table to align as closely as possible to the table borders, possibly even touching the borders. The `cellpadding` and `cellspacing` attributes give you good overall control of the table's appearance.

## Page Layout with Tables

At the beginning of this chapter, I indicated that designers have used tables for page layout and to display tabular information. You will still find many examples of table-based layouts if you peek at another designer's source code. This method of design grew out of the old (mid-1990s to early 2000s) inconsistencies in browser support for CSS. All browsers supported tables and in generally the same way, so web designers latched on to the table-based method of content creation to achieve the same visual page display across all browsers. However, now that support for CSS is relatively similar across all major browsers, designers can follow the long-standing standards-based recommendation **not** to use tables for page layout.

The World Wide Web Consortium (W3C), the standards body that oversees the future of the Web, promotes style sheets as the proper way to lay out pages (instead of using tables). Style sheets are ultimately much more powerful than tables, which is why the bulk of this book teaches you how to use style sheets for page layout.

The main reasons for avoiding using tables for layout include the following:

- Mixing presentation with content—One of the goals of CSS and standards-compliant web design is to separate the presentation layer from the content layer.
