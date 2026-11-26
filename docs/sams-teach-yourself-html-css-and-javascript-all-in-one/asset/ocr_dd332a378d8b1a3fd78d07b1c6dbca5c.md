Figure 8.2 shows an example of color usage that could easily go into a web design Hall of Shame. I can't imagine ever using these combinations of colors and styles in a serious website, but it serves here as an example of how color style could be applied to various elements.

![](bbox=[0.11, 0.22, 0.61, 0.51])

FIGURE 8.2
Background, text, and border colors can all be set using CSS.

Listing 8.1 shows the XHTML and CSS styles used to produce Figure 8.2.

```
LISTING 8.1 Using Styles to Produce Background, Text, and Border Colors

<%@ page version="1.0" encoding="UTF-8"%>
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Background, Text, and Border Colors</title>
</head>
<body>
<h1>Background, Text, and Border Colors</h1>
<p style="background-color:#CCCCCC;"
border:1px solid #000000; color:#FF0000">
Grey paragraph, black border, red text with a
<span style="color:#FFA500">orange span/span>.</p>
<div style="width:300px; height:75px; margin-bottom: 12px;
background-color:#000000; border:2px dashed #FF0000;">
```