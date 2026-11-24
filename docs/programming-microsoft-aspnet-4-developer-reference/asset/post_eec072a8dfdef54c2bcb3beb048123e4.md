

<tr>
    <td colspan="2">
        <i>To contact this customer, please call <b><%# Eval("Phone") %></b></i>
    </td>
</tr>
</ItemTemplate>

The first row contains two cells: one for the company name, and one for the country/region. The second row shows the phone number on a single-cell row. Both rows are rendered for each record bound to the ListView control. Figure 11-2 demonstrates the markup you obtain in this way.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_504_0.png)

FIGURE 11-2 A tabular layout built with the ListView control.

As you can see in the figure, some extremely simple styles have been applied to the table items. In particular, the <th> tags and the <td> tag of the second row have been styled to show a bottom border. Style properties can be applied using CSS styles or explicit inline style properties, as shown next. (Once again, although inline styles are supported in ASP.NET, they are considered a deprecated technique. You should always go with CSS classes.)

```
<th style="border-bottom:solid 3px black;">Company</th>
```

When comparing this sort of flexibility with the GridView control, the GridView control provides a number of free facilities, but it doesn't offer as much flexibility in design, as seen in this example. To choose, you have to first evaluate your requirements and make a choice between flexibility of rendering and functions to implement.

## Using Alternate Rendering for Data Items

ItemTemplate is mandatory in a ListView control and indicates the template to use for each bound item. The AlternatingItemTemplate property can be used to differentiate every other item, as shown in Figure 11-3.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_505_0.png)

FIGURE 11-3 A tabular layout built with the ListView control using an alternating item template.

Most of the time, the alternating item template just features the same layout as regular items but styles it differently. However, changes to the template are allowed to any extent that can keep your users happy. The following code uses a small indentation for alternating rows:

```
<AlternatingItemTemplate>
<tr>
<td>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<asp:Label runat="server" ID="lblCompany" Text='<%# Eval("CompanyName") %>' />
</td>
</tr>
<td>
    <asp:Label runat="server" ID="lblCountry" Text='<%# Eval("Country") %>' />
</td>
</tr>
<tr>
<td>
&nbsp;&nbsp;&nbsp;&nbsp;
<i>To contact this customer, please call <b><%# Eval("Phone") %></b></i>
</td>
</tr>
</AlternatingItemTemplate>
```

Figure 11-4 shows the result.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_506_0.png)

FIGURE 11-4 Using a slightly different layout for alternating items.

## Reflecting On the Table Layout

HTML tables are an essential, but too often abused, piece of the Web jigsaw puzzle. HTML tables were designed for presenting tabular information. And they are still great at doing this. So any developer of a Web page that needs to incorporate a matrix of data is correct in using HTML tables. The problem with tables is that they are often used to define the page layout—a task they weren’t designed for.

To illustrate, a grid control that uses HTML tables to output its content is more than acceptable. A tree-view control that uses HTML tables to list its contents is less desirable. It’s not by mere chance that the ASP.NET team released the CSS adapter toolkit to allow you to change the rendering engine of some controls to make them inherently more CSS-friendly. And the TreeView is just one of the controls whose rendering style can be modified by using the toolkit.

> Note Using tables for creating multicolumn layouts—which is still common these days in most Web sites—has a number of significant drawbacks. Tables require a lot of code (or tags if you create tables declaratively) that has little to do with the data you intend to display through them. This code is tedious to write, verbose, and difficult to maintain. Worse yet, it makes for longer downloads and slower rendering in the browsers (a factor of growing importance for wireless devices). In addition, tables tend to mix up information and layout instead of forcing you to keep them neatly separated, and they result in less accessible content.

## Building a Flow Layout

Visual Studio provides some facilities to work with ListView controls. Specifically, once you have bound the control to a data source, Visual Studio queries the data source and offers to generate some templates for you.

## Definition of the Overall Layout

A flow layout is the simplest layout you can get. It requires only that you define a container—typically, a <div>—and then the markup for each record. The ListView control simply composes the resulting markup by concatenating the markup in a unique flow of HTML tags. Needless to say, the resulting markup can flow horizontally or vertically, depending on the tags you use (block or inline) and the CSS styles you apply.

If you’re looking for a block flow layout, your LayoutTemplate property will probably always look as simple as the one shown here:

```
<LayoutTemplate>
<div id="ListViewContent" runat="server">
<!-- your markup -->
</div>
</LayoutTemplate>
```

If you opt for a <span> tag, instead of getting a new block you get a piece of markup that flows inline with the rest of the ASP.NET page.

Note that in ASP.NET 4 the LayoutTemplate is optional. You can get the same results if you simply wrap the markup directly in an ItemTemplate element, as shown here:

```
<ItemTemplate>
    <!-- your markup -->
</ItemTemplate>
```

This approach simplifies the definition of a ListView without loss of programming power and generality.

## Definition of the Item Layout

A good example of a flowing template is shown in Figure 11-1. Here's another example:

```
<ItemTemplate>
    <div class="border">
        <div ID="b">
            <asp:Label ID="IDLabel" runat="server" Text='<%# Eval("ID") %>' />
        </div>
        <br />
        <div>Company Name:</div>
        <asp:Label ID="CompanyNameLabel" runat="server"
            Text='<%# Eval("CompanyName") %>' />
        <br />
        <div>Contact Name:</div>
        <asp:Label ID="ContactNameLabel" runat="server"
            Text='<%# Eval("ContactName") %>' />
        <br />
        <div>Contact Title:</div>
        <asp:Label ID="ContactTitleLabel" runat="server"
            Text='<%# Eval("ContactTitle") %>' />
    </div>
</ItemTemplate>
```

The <div> tag normally creates a new block of markup and breaks the current flow of HTML. However, if you give it the float:left CSS style, it will float in the specified direction. As a result, the block of markup forms a horizontal sequence that wraps to the next line when the border of the browser's window is met. Figure 11-5 offers a preview.

> Note In the previous chunk of HTML markup, I used <span> and <div> tags with styles applied and also mixed CSS styles with HTML tags used for controlling the appearance of the page, such as <b> and <br/>. This approach is clearly arguable. The reason why I haven't opted for a niftier, pure CSS-based code in the snippet is clarity. By reading which CSS styles are applied to which tag, you can more easily make sense of the output depicted in Figure 11-5.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_509_0.png)

FIGURE 11-5 Using the float CSS attribute to display <div> tags as a horizontal sequence.

## Building a Tiled Layout

Admittedly, the output of Figure 11-5 is not really attractive, even though it contains a few elements that, if improved a bit, might lead to more compelling results. The output of Figure 11-5 shows blocks of markup that flow horizontally and wrap to the next row. However, they share no common surrounding layout. In other words, those blocks are not tiled. To build a perfectly tiled output, you need to leverage group templates.

## Grouping Items

So far we've used the ListView control to repeat the item template for each bound record. The GroupTemplate property adds an intermediate (and optional) step in this rendering process. When you specify a group template, the total number of bound records is partitioned in groups and the item template is applied to the records in each group. When a group has been rendered, the control moves to the next one. Each group of records can have its own particular template—the group template—and a separator can be inserted between items and groups. How is the size of each determined? That has to be a fixed value that you

