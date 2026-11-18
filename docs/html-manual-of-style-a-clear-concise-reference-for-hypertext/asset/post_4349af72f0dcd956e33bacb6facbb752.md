
affected! This is illustrated in Example 3.7 using the self-describing element trick of Example 3.5.

### Example 3.7: Using keyword font property values

```
<!DOCTYPE html>
<html>
<head>
<title>Example 3.7</title>
<style type="text/css">
body { padding: 24px; }
p:before { content: attr(style); }
</style>
</head>
<body>
<p style="font: bold x-small sans-serif;"><br/>
<span style="font: caption;"><br/>
<span style="font: small-caption;"><br/>
<span style="font: icon;"><br/>
<span style="font: menu;"><br/>
<span style="font: message-box;"></span>
</p>
<p style="font: bold x-large sans-serif;"><br/>
<span style="font: caption;"><br/>
<span style="font: small-caption;"><br/>
<span style="font: icon;"><br/>
<span style="font: menu;"><br/>
<span style="font: message-box;"></span>
</p>
</body>
</html>
```

Figure 3.7 shows how the keyword font properties of Example 3.7 appear in a browser. Note how the second paragraph has expanded line height but the displayed font sizes are the same as the first paragraph.

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_148_0.png)

Figure 3.7: Keyword font properties and their relation to font size and line height

## COLORS

Perhaps just as important as typography, color adds information and sets expectations for the tone and mood of a page. The color property takes a color value or the inherit keyword and sets an element's foreground color. This includes the color of any text, the color of any list bullets, and the color of any border the element may have, provided it is not otherwise set by a border or border-color property.

Color values may be specified in any of five formats: color names, RGB values, RGB percentages, and short and long hexadecimal values. Color names are the easiest and include most of the colors in the basic crayon box:

| red | orange | yellow | green |
| --- | --- | --- | --- |
| blue | teal | aqua | fuchsia |
| lime | maroon | navy | olive |
| purple | black | gray | silver |
| white | | | |

These 17 colors are from the CSS2.1 specification. The CSS3 specification expanded the number of names to 140 colors, matching the set of color names in the X11 window standard, including brown, pink, tan, cyan, magenta, gold, and the ever-popular chartreuse. For example:

```
p.crazy { color: chartreuse; }
```

In general, authors are advised to use colors from the set of 17 names to ensure that their colors are displayed correctly on the widest variety of devices. Color values can be precisely defined by giving a triplet of values for the component colors red, green, and blue (RGB). Each component color is represented by a number from 0 to 255, or by a percentage from 0 percent to 100 percent, signifying how much of that color to contribute—from none to the display's maximum brightness. If all the component colors have the same value, the resulting color will be along the gray scale. Here are a couple examples:

```
.nav li a { color: rgb(0,0,51); } /* very dark blue */
address { color: rgb(255,255,255); } /* white */
```

Colors can also be specified using hexadecimal (base 16) notation. The long-format hexadecimal notation is a hash mark (#) followed by six hexadecimal digits. A hexadecimal digit is one of the digits from 0 to 9 or a letter from a to f, standing in for the numbers 10 through 15. The digits are grouped into pairs. The first two digits represent the red component, the second two represent the green component, and the last two represent blue. Table 3.2 shows the 17 CSS2.1 colors and their corresponding decimal, percentage, and hexadecimal values.

### Table 3.2: CSS2.1 colors

| Color Name | RGB Decimal | RGB Percentage | Hexadecimal |
| :--- | :--- | :--- | :--- |
| black | rgb(0,0,0) | rgb(0%,0%,0%) | #000000 |
| white | rgb(255,255,255) | rgb(100%,100%,100%) | #ffffff |
| red | rgb(255,0,0) | rgb(100%,0%,0%) | #ff0000 |
| yellow | rgb(255,255,0) | rgb(100%,100%,0%) | #ffff00 |
| green | rgb(0,128,0) | rgb(0%,50%,0%) | #008000 |
| aqua | rgb(0,255,255) | rgb(0%,100%,100%) | #00ffff |

### Table 3.2: CSS2.1 colors (continued)

| Color Name | RGB Decimal | RGB Percentage | Hexadecimal |
| :--- | :--- | :--- | :--- |
| blue | rgb(0,0,255) | rgb(0%,0%,100%) | #0000ff |
| fuchsia | rgb(255,0,255) | rgb(100%,0%,100%) | #ff00ff |
| gray | rgb(128,128,128) | rgb(50%,50%,50%) | #808080 |
| silver | rgb(192,192,192) | rgb(75%,75%,75%) | #c0c0c0 |
| orange | rgb(255,170,0) | rgb(100%,67%,0%) | #ffaa00 |
| olive | rgb(128,128,0) | rgb(50%,50%,0%) | #808000 |
| lime | rgb(0,255,0) | rgb(0%,100%,0%) | #00ff00 |
| teal | rgb(0,128,128) | rgb(0%,50%,50%) | #008080 |
| purple | rgb(128,0,128) | rgb(50%,0%,50%) | #800080 |
| navy | rgb(0,0,128) | rgb(0%,0%,50%) | #000080 |
| maroon | rgb(128,0,0) | rgb(50%,0%,0%) | #800000 |

Many years ago computer monitors could display only 256 colors (including black and white). Of these 256 colors, only 216 of them would reliably display the same on both Windows and Macintosh computers. This set was referred to as the “web-safe” color set. These web-safe colors are distributed evenly throughout the entire set of colors such that they occur whenever all the components are even multiples of 20 percent, which is the same as multiples of 51 decimal. Converted to hexadecimal, web-safe colors occur when all the components have one of these values: 00, 33, 66, 99, cc, or ff. An example is #3366ff.
Today, most devices, including mobile devices, can display thousands or millions of colors. Sticking with web-safe colors is not as important as it once was. Nevertheless, many web designers still use web-safe colors because they are easier to remember and it helps keep the colors consistent from page to page.

CSS also accepts a shorthand hexadecimal notation consisting of the hash sign followed by three hexadecimal digits. The idea is that each of the three digits will be duplicated so that #f00 is equal to #ff0000 (red), for example, or #666 is equal to #666666 (dark gray).

## BACKGROUND PROPERTIES

There is little point in controlling the foreground color of text if there isn't also a way to specify background colors. The background-color property does just that, using the same color value notation as the foreground color property. For example:

```
body { background-color: #eee; } /* very light gray */
ul.hilite { background-color: yellow; }
div.tip { background-color: rgb(204,204,255); } /* light blue */
```

The background color fills the entire area occupied by the element, including the padding and extending to the outer edge of the border. The HTML code in Example 3.8 features a division with a fat dotted border. The result is shown in Figure 3.8.

### Example 3.8: HTML and CSS for background colors

```
<!DOCTYPE html>
<html>
<head>
<title>Example 3.8</title>
<style type="text/css">
body { background-color: #aaa; } /* Light gray page */
div { color: white; } /* white text and border */
div {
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

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_152_0.png)

Figure 3.8: Background colors and element borders

The background-color property can also have the keywords transparent and inherit as values. inherit means to use the same background color as the element's parent element, and transparent means to cancel any background color the element has and let the parent element's background show through.

In addition to colors, an element's background can be filled with an image using the background-image property and a URL value. CSS provides three additional background properties to manage the position of the background image. Here is an example showing all the background properties:

```
div.cute {
background-color: pink;
background-image: url(images/cute.png);
background-repeat: no-repeat;
background-attachment: fixed;
background-position: top center;
}
```

Note that URLs in CSS are written without quotes and, in a stylesheet file, are relative to the stylesheet's location rather than the location of the HTML file. In addition to a URL, the background-image property can have the keyword value none to remove any background image from previous settings.

Preference is given to the background image over the background color. If a background image completely fills the element, none of the background color will show unless the image itself has transparent areas. The background-repeat property controls how the image fills the element if it is smaller than
