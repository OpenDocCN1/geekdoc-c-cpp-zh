# BACKGROUND PROPERTIES

There is little point in controlling the foreground color of text if there isn't also a way to specify background colors. The background-color property does just that, using the same color value notation as the foreground color property. For example:

```
body
ul.hilite

div.tip
{ background-color: #eee; } /* very light gray */
{ background-color: yellow; }
{ background-color: rgb(204,204,255); } /* light blue */
```

The background color fills the entire area occupied by the element, including the padding and extending to the outer edge of the border. The HTML code in Example 3.8 features a division with a fat dotted border. The result is shown in Figure 3.8.

# Example 3.8: HTML and CSS for background colors

```
<!DOCTYPE html>
<html>
<head>
<title>Example 3.8</title>
<style type="text/css">
body { background-color: #aaa; } /* Tight gray page */
div { color: white; } /* white text and border */
width: 100px;
height: 160px;
margin: 36px;
font-size: 4em;
border: 10px dotted; /* not a solid border */
background-color: #333; /* dark gray background */
}
</style>
</head>
<body>
<div align="center">l&cent;</div>
</body>
</html>
```