
the values top, bottom, middle, and baseline may be specified for the vertical-align property of td and th elements. A top value causes the top of the content of the cell to coincide with the top of the row containing the cell, bottom makes the bottom of the content coincide with the bottom row, and middle centers the content within the row. If multiple cells specify baseline, then the baselines of their first lines of text will be aligned with one another. If baseline is specified for a cell containing a single inline element, then the bottom of the image is treated as the baseline of the cell for alignment purposes. The baseline cells are displayed as high as possible within the row while keeping the content of all cells within the row.

CSS2 also specifies two different models for how borders should be handled: a separate model in which each cell has its own border, and a collapse model in which adjacent cell borders may be collapsed into a single border. The user agent style sheets for both Mozilla 1.4 and IE6 apparently specify the separate model as the default. You can override the default by assigning a value of collapse or separate to the border-collapse style property of a table element. Full details of CSS support for tables are well covered in Chapter 17 of the CSS2 specification, which should not be hard to understand if you have mastered the material in this chapter. So I will not cover tables further here.

### 3.10.3 Cursor Styles

CSS specifies a number of different cursor styles that can be used. The initial value for the cursor property is auto, which allows the browser to choose a cursor style as it deems appropriate. Mozilla 1.4, for example, will display a text cursor when the mouse is over text, a pointing finger when over a hyperlink, an arrow and hourglass when a link is clicked and a new document is loading, and an arrow in most other contexts. Other keywords that can be used to specify a value for the cursor property include default (often an arrow), text (used over text that may be selected), pointer (often used over hyperlinks), and progress (often used when a link is clicked). Some other keywords produce cursors that would normally be seen outside the browser client area, such as move (used to indicate window movement), various resizing arrows (e-resize, ne-resize, sw-resize, and other compass points), wait (program-busy, often an hourglass), and help (often an arrow with a question mark).

Like some other properties, cursor is normally used by scripts running within the browser, a topic covered in Chapter 5.

### 3.11 Case Study

We'll now create a style sheet suitable for our blogging application and also modify our previous view-blog document, formatting it using style properties rather than tables. For colors, fonts, and to a lesser extent spacing, our style sheet will be similar to the Oldstyle style sheet available as part of W3C's Core Styles project (http://www.w3.org/StyleSheets/Core/), giving us an opportunity to see some real-world styling (and something that looks much better than anything I would have produced). Ultimately, the style sheet and markup changes presented in this section will transform the view-blog page from that shown in Figure 2.31 to that shown in Figure 1.12.

```
/* The W3C Core Styles, Copyright © 1998 W3C (mit, inria, Keio). All
Rights Reserved. W3C liability, trademark, document use and software
licensing rules apply. See
http://www.w3.org/Consortium/Legal/ipr-notice.html

This is a modified version of the Oldstyle style sheet available
at http://www.w3.org/StyleSheets/Core/
A list of modifications made to the original Oldstyle style sheet is
at http://www.maths.duq.edu/~jackson/webtech/OldstyleMods.txt */
```

```
body {
    background-color: #fffff5;
    font-family: "Verdana", "Myriad Web", "Syntax", sans-serif;
    font-size-adjust: .58;
    margin: 1.5em 5%;
}
p {
    margin-top: .75em;
    margin-bottom: .75em;
}
h1 {
    font-family: "Georgia", "Minion Web", "Palatino",
        "Book Antiqua", "Utopia", "Times New Roman",
        serif;
    font-size-adjust: .4;
    font-size: 2.0em;
    font-weight: 600;
    color: #000;
}
hr {
    height: 1px;
    background-color: #999;
    border-style: none;
}
```

FIGURE 3.36 Style rules for nonanchor elements.

The style sheet rules we create will all be stored in a file named style.css. Each of the HTML documents for the application will be modified to include this style sheet file using markup such as

```
<link rel="stylesheet" href="style.css" type="text/css" />
```

in the head element of the document. Note that the relative URL used in the href attribute assumes that the HTML files and style.css file all reside within the same directory.

Figure 3.36 shows the first portion of the style.css file. The four rules shown each have a selector string that is a type selector. The first rule states that the background color of the body will be slightly off-white (recall that white is #ffffff). The default font family (unless overridden by another element) will be Verdana or, if Verdana is not available to the browser, one of three other font families listed (the final option is the generic sans-serif

```
/* Hyperlinks */
a {
    font-weight: bold;
    text-decoration: none;
}
a:link {
    color: #33F;
    background: #fffff5;
}
a:visited {
    color: #93C;
    background: #fffff5;
}
a:active {
    color: black;
    background: #ccf;
}
a:hover {
    color: #fffff5;
    background: #33F;
}
```

FIGURE 3.37 Style rules for anchor elements.

family). The font-size-adjust property, which is not supported by IE6, has an effect if the first font family is not available. Given an appropriate specified value, the size of the selected font family is scaled so that its ex height is roughly the same as that of the first font family. This should make the letters appear to be about the same size regardless of the font actually used. Finally, notice that the left and right margins of the body are set at 5% of the width of the browser window, providing side margins that change as the window width changes.

The p and h1 rules are reasonably straightforward, although the h1 rule does use a numeric value for its font-weight property. This value corresponds to two steps bolder than normal and one step lighter than bold. The hr rule turns off the border, which the user agent style sheets for both IE6 and Mozilla 1.4 apparently turn on, and instead displays only a 1-pixel-high gray line. Note the use of both three-digit and six-digit color values.

Figure 3.37 shows the style rules related to hyperlinks (anchor elements). The first rule makes links bold and removes the underlining that would normally be associated with links. The remaining pseudo-class rules change the text and background colors of a hyperlink depending on its status, as described earlier.

So far, we have been slightly adapting the W3C Oldstyle Core style for our purposes. We next want to create a number of style rules specifically for the blog-view document. Recall that this document has three overall segments: an image above two segments, the blog entries on the left, and some navigation hyperlinks on the right. It is natural to lay out these segments by creating div elements and positioning them using CSS. Figure 3.38 shows the structure of the body of the new document (still called index.html).

The corresponding style rules are given in Figure 3.39. The first two rules center the top image and the body (main portion) of the document, which contains the blog entries and navigation links. It also fixes a width for the body portion of the document. This value

```
<div class="imgcentered">
<!-- Banner image -->
<img src="banner.gif" width="438" height="120"
alt="My Own Blog!" />
</div>
<div class="bodycentered">
<div class="leftbody">
<!-- Blog entries -->
<div class="entry">
</div>
<hr />
<div class="entry">
...
</div>
</div>
<div class="rightbody">
<!-- Side information -->
</div>
</div>
</div>
```

FIGURE 3.38 Structure of the HTML document for the view-blog page using CSS rather than a table for layout.

```
/* Classes for view-blog page */
.imgcentered {
width: 438px;
margin-left: auto;
margin-right: auto;
}
.bodycentered {
width: 660px;
margin-left: auto;
margin-right: auto;
}
.leftbody {
width: 410px;
float: left;
}
.rightbody {
width: 230px;
float: right;
}
.entry {
margin-top: .75em;
margin-bottom: .75em;
}
```

FIGURE 3.39 Style rules for div elements used for positioning.
