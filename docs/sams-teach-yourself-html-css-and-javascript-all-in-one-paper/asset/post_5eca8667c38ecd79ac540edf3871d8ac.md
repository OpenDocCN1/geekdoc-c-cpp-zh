
### FIGURE 11.11 Creating a nested navigation list (but one that is not yet styled well).

![](img/3870a92c21cd6c467f898ec70773caaf_250_0.png)

To ensure both sets of list items are styled appropriately, make sure that the style sheet selectors clearly indicate the hierarchy of the lists. To do that, use entries such as #nav ul and #nav ul li for the first level of lists and #nav ul ul and #nav ul ul li for the second level of lists. Listing 11.4 shows the new version of style sheet entries and HTML that produces the menu shown in Figure 11.12.

### LISTING 11.4 Multilevel Vertical Navigation in a List

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
 "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>About Us</title>
<style type="text/css">
body {
 font: 12pt Verdana, Arial, Georgia, sans-serif;
}
#nav {
 width:150px;
 float:left;
 margin-top:12px;
 margin-right:18px;
}
#content {
 width:550px;
 float:left;
}
#nav a {
    text-decoration: none;
}
#content a {
    text-decoration: none;
    font-weight: bold;
}
#nav ul {
    list-style: none;
    margin: 12px 0px 0px 0px;
    padding: 0px;
}
#nav ul li {
    border-bottom: 1px solid #ffffff;
}
#nav ul li a:link, #nav ul li a:visited {
    font-size: 10pt;
    font-weight: bold;
    display: block;
    padding: 3px 3px 3px 3px;
    background-color: #628794;
    color: #ffffff;
}
#nav ul li a:hover, #nav ul li a:active {
    font-size: 10pt;
    font-weight: bold;
    display: block;
    padding: 3px 3px 3px 3px;
    background-color: #6A64A8;
    color: #900000;
}
#nav ul ul {
    margin: 0px;
    padding: 0px;
}
#nav ul ul li {
    border-bottom: none;
}
#nav ul ul li a:link, #nav ul li a:visited {
    font-size: 8pt;
    font-weight: bold;
    display: block;
    padding: 3px 0px 3px 19px;
    background-color: #628794;
    color: #ffffff;
}
#nav ul ul li a:hover, #nav ul li a:active {
    font-size: 8pt;
    font-weight: bold;
    display: block;
    padding: 3px 0px 3px 18px;
    background-color: #6A64A8;
    color: #000000;
}
</style>
</head>

<body>
<div id="nav">
<ul>
<li><a href="#">Mission</a></li>
<li><a href="#">History</a></li>
<li><a href="#">Executive Team</a></li>
<ul>
<li><a href="#">&raquo; CEO</a></li>
<li><a href="#">&raquo; CFO</a></li>
<li><a href="#">&raquo; COO</a></li>
<li><a href="#">&raquo; Other Minions</a></li>
</ul>
</li>
<li><a href="#">Contact Us</a></li>
</ul>
</div>
<div id="content">
<h1>About Us</h1>
<p>On the introductory pages of main sections, it can be useful
to repeat the secondary navigation and provide more context,
such as:</p>
<ul>
<li><a href="#">Mission</a>: Learn more about our corporate
mission and philanthropic efforts.</li>
<li><a href="#">History</a>: Read about our corporate history
and learn how we grew to become the largest widget maker
in the country.</li>
<li><a href="#">Executive Team</a>: Our team of executives makes
the company run like a well-oiled machine (also useful for
mixing metaphors).</li>
<li><a href="#">Contact Us</a>: Here you can find multiple
methods for contacting us (and we really do care what you
have to say.</li>
</ul>
</div>
</body>
</html>
```

The different ways of styling vertical navigation are limited only by your own creativity. You can use colors, margins, padding, background images, and any other valid CSS to produce vertical navigation that is quite flexible and easily modified. If you type CSS vertical navigation in your search engine, you will find thousands of examples—and they are all based on the simple principles you've learned in this chapter.

![](img/3870a92c21cd6c467f898ec70773caaf_253_0.png)

### FIGURE 11.12 Creating two levels of vertical navigation using CSS.

## Creating Horizontal Navigation with CSS

The lessons on navigation began with vertical navigation because the concept of converting a list into navigation is easier to grasp when the navigation still looks like a list of items that you might write vertically on a piece of paper, like a grocery list. When creating horizontal navigation, you still use HTML list elements but instead of a vertical display achieved by using the inline value of the display property for both the <ul> and the <li>, use the block value of the display property instead. It really is as simple as that.

Listing 11.5 shows a starting point for a page featuring horizontal navigation. The package contains two main <div> elements: one for the header and one for the content. The header <div> contains a logo <div> and a navigation <div> floated next to each other. The list that appears in the navigation <div> has a display property value of inline for both the list and the list items. You can see these elements and their placement in Figure 11.13.

### LISTING 11.5 Basic Horizontal Navigation from a List

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>ACME Widgets LLC</title>
<style type="text/css">
body {
    font: 12pt Verdana, Arial, Georgia, sans-serif;
}
#header {
    width: auto;
}
#logo {
    float:left;
}
#nav {
    float:left;
}
#nav ul {
    list-style: none;
    display: inline;
}
#nav li {
    display: inline;
}
#content {
    width: auto;
    float: left;
    clear: left;
}
#content a {
    text-decoration: none;
    font-weight: bold;
}
</style>
</head>
<body>
<div id="header">
<div id="logo">
<img src="acmewidgets.jpg" alt="ACME Widgets LLC" />
</div>
<div id="nav">
<ul>
<li><a href="#">About Us</a></li>
<li><a href="#">Products</a></li>
<li><a href="#">Support</a></li>
<li><a href="#">Press</a></li>
</ul>
</div>
</div>
<div id="content">
<p><strong>ACME Widgets LLC</strong> is the greatest widget-maker
in all the land.</p>
<p>Don't believe us? Read on...</p>
<ul>
<li><a href="#">About Us</a>: We are pretty great.</li>
<li><a href="#Products">Our products are the best.</a></li>
<li><a href="#Support">Support</a>: It is unlikely you will need support, but we provide it anyway.</li>
<li><a href="#Press">Press</a>: Read what others are saying (about how great we are).</li>
</ul>
</div>
</body>
</html>
```

![](img/3870a92c21cd6c467f898ec70773caaf_255_0.png)

### FIGURE 11.13 Creating functional—but not necessarily beautiful—horizontal navigation using inline list elements.

Modifying the display of this list occurs purely through CSS; the structure of the content within the HTML itself is already set. To achieve the desired display, use the following CSS. First, modify the <div> with the id of nav to be a particular width, display a background color and border, and use a top margin of 85 pixels (so that it displays near the bottom of the logo).

```
#nav {
	float:left;
	margin: 85px 0px 0px 0px;
	width: 400px;
	background-color: #628794;
	border: 1px solid black;
}
```

The definition for the <ul> remains the same as in Listing 11.5, except for the changes in margin and padding:

```
#nav ul {
	margin: 0px;
	padding: 0px;
	list-style: none;
	display: inline;
}
```

The definition for the <li> remains the same as in Listing 11.5, except it
has been given a line-height value of 1.8em:

```
#nav li {
display: inline;
line-height: 1.8em;
}
```

The link styles are similar to those used in the vertical navigation; these
entries have different padding values, but the colors and font sizes remain
the same:

```
#nav ul li a:link, #nav ul li a:visited {
font-size: 10pt;
font-weight: bold;
text-decoration: none;
padding: 7px 10px 7px 10px;
background-color: #628794;
color: #ffffff;
}
```

```
#nav ul li a:hover, #nav ul li a:active {
font-size: 10pt;
font-weight: bold;
text-decoration: none;
padding: 7px 10px 7px 10px;
background-color: #6a6a48;
color: #000000;
}
```

Putting these styles together, you produce the display shown in Figure 11.14.

When the user rolls over the navigation elements, the background and text
colors change in the same way they did when the user hovered her mouse
over the vertical navigation menu. Also, just as you did with the vertical
navigation menu, you can use nested lists to produce drop-down functionality in your horizontal menu. Try it yourself!
