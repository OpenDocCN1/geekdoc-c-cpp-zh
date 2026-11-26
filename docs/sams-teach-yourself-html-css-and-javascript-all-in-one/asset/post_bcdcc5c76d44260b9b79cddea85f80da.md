
## CHAPTER 6

### Using Tables to Display Information

In this chapter, you learn how to build HTML tables you can use to control the spacing, layout, and appearance of tabular data in your web content. Although you can achieve similar results using CSS, there are definitely times when a table is the best way to present information, and you'll find that tables are useful for arranging information into rows and columns. I will also explain how designers have used tables for page layout in the past and how that isn't always the best idea. Before we begin, just remember a table is simply an orderly arrangement of content into vertical columns and horizontal rows.

## Creating a Simple Table

A table consists of rows of information with individual cells inside. To make tables, you have to start with a <table> tag. Of course, you end your tables with the </table> tag. If you want the table to have a border, use a border attribute to specify the width of the border in pixels. A border size of 0 or none (or leaving the border attribute out entirely) will make the border invisible, which is handy if you find yourself using a table as a page layout tool (not recommended).

With the <table> tag in place, the next thing you need is the <tr> tag. The <tr> tag creates a table row, which contains one or more cells of information before the closing </tr>. To create these individual cells, use the <td> tag (<td> stands for table data). Place the table information between the <td> and </td> tags. A cell is a rectangular region that can contain any text, images, and HTML tags. Each row in a table consists of at least one cell. Multiple cells within a row form columns in a table.

## WHAT YOU'LL LEARN IN THIS CHAPTER:

- How to create simple tables
- How to control the size of tables
- How to align content and span rows and columns within tables

### TIP

As you read this chapter, think about how arranging text into tables could benefit your web content. The following are some specific ideas to keep in mind:

- The most obvious application of tables is to organize tabular information, such as a multicolumn list of names and numbers.
- Whenever you need multiple columns of text or images, tables are the answer.

### TIP

Some style properties enable you to take much more control over table borders. For example, you can set the border width (border-width), style (border-style), and color (border-color). These properties work fine, but you have to apply them to each table element, which can be cumbersome even if you use classes for your table row or table cell elements.

There is one more basic tag involved in building tables. The <th> tag works exactly like a <td> tag except <th> indicates that the cell is part of the heading of the table. Most web browsers render the text in <th> cells as centered and boldface.

You can create as many cells as you want, but each row in a table should have the same number of columns as the other rows. The HTML code shown in Listing 6.1 creates a simple table using only the four table tags I’ve mentioned thus far. Figure 6.1 shows the resulting page as viewed in a web browser.

## LISTING 6.1 Creating Tables with the <table>, <tr>, <td>, and <th> Tags

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Baseball Standings</title>
</head>

<body>
<h1>Baseball Standings</h1>
<table>
<tr>
<th>Team</th>
<th>W-L</th>
<th>Pct.</th>
</tr>
<tr>
<td>Los Angeles Dodgers</td>
<td>82-78</td>
<td>.512</td>
</tr>
<tr>
<td>San Diego Padres</td>
<td>79-81</td>
<td>.494</td>
</tr>
<tr>
<td>San Francisco Giants</td>
<td>75-85</td>
<td>.469</td>
</tr>
<tr>
<td>Colorado Rockies</td>
<td>68-92</td>
<td>.425</td>
</tr>
LISTING 6.1 Continued
<tr>
<td>Arizona Diamondbacks</td>
<td>40-43</td>
<td>.482</td>
<td>19-5.5</td>
</tr>
<tr>
<td>San Diego Padres</td>
<td>39-39</td>
<td>.500</td>
<td>162-62</td>
</tr>
</table>
</body>
</html>
```

### TIP

HTML ignores extra spaces between words and tags. However, you might find your HTML tables easier to read (and less prone to time-wasting errors) if you use spaces to indent <tr> and <td> tags, as I did in Listing 6.1.

![](img/dc3540d1870e97001a88e6a215b15714_117_0.png)

## FIGURE 6.1

The HTML code in Listing 6.1 creates a table with six rows and four columns.

The table in the example contains baseball standings, which are perfect for arranging in rows and columns—if not a little plain. You'll learn to jazz things up a bit during this chapter. The headings in the table show the Team, Wins (W), Losses (L), and Games Behind (GB) in the standings.

Although we did not apply any styles to the HTML in Listing 6.1, you can use any text style in a table cell. However, styles or HTML tags used in one cell don't carry over to other cells, and tags from outside the table don't apply within the table. For example, consider the following table:

```
<p style="font-weight:bold">
<table>
<tr>
<td style="font-style:italic">hello</td>
<td>there</td>
</tr>
</table>
</p>
```

In this example, the <p> tag is used around a table to demonstrate how tables are immune to outside tags. The word there would be neither boldface nor italic because neither the font-weight:bold style outside the table nor the font-style:italic style from the previous cell affects it. In this example, the word hello is in italics, however.

To boldface the words hello and there, change the table code to this:

```
<table style="font-weight:bold">
<tr>
<td style="font-style:italic">Hello</td>
<td>there</td>
</tr>
</table>
```

In this example, both words are in bold and the word hello is italicized as well. Of course, you don't have to apply styles at the table level. The font-weight:bold style could just as easily be applied to each cell individually; you could repeat style="font-weight:bold" in each cell or create a class in your style sheet and use class="classname" in each cell—it's your choice.

## Controlling Table Sizes

When a table width is not specified, the size of a table and its individual cells automatically expand to fit the data you place into it. However, you can choose to control the exact size of the entire table by using width and/or height styles in the <table> tag. You can also control the size of each cell by putting width and height styles in the individual <td> tags. The width and height styles can be specified as either pixels or percentages. For example, the following code creates a table 500 pixels wide and 400 pixels high:

```
<table style="width:500px; height:400px">
```

To make the first cell of the table 20% of the total table width and the second cell 80% of the table width, type the following:

> NOTE
> There are actually width and height HTML attributes that were deprecated in the move to XHTML, and you might still see them when you look at other designers' code. These attributes still work in web browsers, but you should use the width and height style properties instead because they represent the appropriate use of XHTML.

```
<table style="width:100%">
<tr>
<td style="width:20%">skinny cell</td>
<td style="width:80%">fat cell</td>
</tr>
</table>
```

Notice that the table is sized to 100%, which ensures the table fills the entire width of the browser window. When you use percentages instead of fixed pixel sizes, the table will resize automatically to fit any size browser window while maintaining the aesthetic balance you're after. In this case, the two cells within the table are automatically resized to 20% and 80% of the total table width, respectively.

In Listing 6.2, the simple table from Listing 6.1 is expanded to show specific control over table cell widths.

## LISTING 6.2 Specifying Table Cell Widths

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Baseball Standings</title>
</head>
<body>
<h1>Baseball Standings</h1>
<table>
<tr>
<th style="width:35px;"></th>
<th style="width:175px;">Teams</th>
<th style="width:25px;">W</th>
<th style="width:25px;">L</th>
<th style="width:25px;">Pct</th>
<th style="width:25px;">GB</th>
</tr>
<tr>
<td><img src="losangeles.gif" alt="Los Angeles Dodgers" /></td>
<td>Los Angeles Dodgers</td>
<td>82</td>
<td>68</td>
<td>--</td>
</tr>
<tr>
<td><img src="sanfrancisco.gif" alt="San Francisco Giants" /></td>
<td>San Francisco Giants</td>
<td>54</td>
</table>
</body>
</html>
```
