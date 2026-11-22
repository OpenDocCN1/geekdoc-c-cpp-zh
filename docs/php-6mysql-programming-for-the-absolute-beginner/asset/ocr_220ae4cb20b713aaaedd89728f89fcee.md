file, and it automatically changes in all pages, because you create the headline in only one place and re-use it then. Note that the heading also loads in the stylesheet.

# Viewing the CSS

In a CMS, it's critical that content and layout remain separate. I'm using CSS as my primary layout management tool. At a minimum, I need to define styles for the menu and content area, because the PHP code is placing text in these elements. You can add any other CSS elements you want.

Here's the basic CSS I used:

```
/*
this style places a menu on the left and an item section in
the center. Intended for use with CMS demos for
PHP/MySql for the Abs. Beg. Andy Harris
*/

body {
background-image: url("backgroundRed.png");
}

h1 {
color: #FFFFFF;
font-family: "Comic Sans MS";
text-align: right;
background-image: url("andyGoofy.gif");
background-position: left;
background-repeat: no-repeat;
height: 100px;
border-bottom: 3px double white;
}

.menuPanel {
float: left;
width: 22%;
color: white;
}

.menuPanel li {
```