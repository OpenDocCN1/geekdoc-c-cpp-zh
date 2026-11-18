
border-radius property is not supported by all browsers. However, several browser manufacturers have added proprietary CSS properties to set border corners. These are -moz-border-radius for Mozilla browsers such as Firefox, and -webkit-border-radius for Webkit browsers (Safari and Chrome). Internet Explorer does not support border-radius as of IE version 8. Authors are encouraged to use all proprietary properties when coding CSS for rounded corners for the best results across all browsers. For example:

```
p.welcome {
border: medium solid blue;
border-radius: .5em;
-moz-border-radius: .5em;
-webkit-border-radius: .5em;
}
```

Example 3.15 demonstrates the creation of borders with rounded corners for browsers built on the Mozilla engine, such as Firefox. Figure 3.15 shows how the HTML is displayed on the Firefox browser.

### Example 3.15: HTML for borders with rounded corners

```
<!DOCTYPE html>
<html>
<head>
<title>Example 3.15</title>
<style type="text/css">
body { font: 9pt Tahoma,Verdana,sans-serif; padding: 1em; }
p { padding: 1em; background-color: #ddd; }
/* style */
</style>
</head>

<body>
<p style="border: 2px solid; -moz-border-radius: 10px;">
border: 2px solid;<br>-moz-border-radius: 10px;</p>
<p style="border: 6px outset; -moz-border-radius: 6px;">
border: 6px outset;<br>-moz-border-radius: 6px;</p>
<p style="border: 6px dashed; -moz-border-radius: 10px;">
border: 6px dashed;<br>-moz-border-radius: 10px;</p>
</body>
</html>
```

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_171_0.png)

Figure 3.15: Rounded corners

## LIST STYLES

CSS provides three properties that help authors create lists with style: list-style-type, list-style-position, and list-style-image. A fourth shorthand property, list-style, allows the author to specify all list properties in a single statement. List properties can be applied to list and list item elements. A list item element that doesn't have its own list style properties set inherits those property values from its parent list element. Here are some examples of list-style:

```
ul.nav { list-style-type: none; }
li.selected { list-style: url(images/check.gif) inside; }
```

The set of permissible values for the list-style-type property has undergone some changes over time. The CSS2 specification has about 20 values, whereas CSS2.1 has only a dozen. The draft specification for CSS3 expands the permissible values a couple orders of magnitude with support for many national language symbol sets.

The list-style-image property allows a web designer to use a custom image for a list bullet. The list-style-position property has three permissible values: inside, outside (the default), and inherit. The outside value places the marker some distance outside the list item's border. How far outside is browser-dependent. The inside value places the item marker inside the list item's content box as if it were an inline element. You can easily see the difference by putting a border around the list items, as shown in Figure 3.16.

For unordered lists, the following values are supported by most browsers: none, disc, circle, square, and inherit. Figure 3.16 illustrates the first four of these values in two lists. The first has a list-style-position value of outside, and the second has the value inside. Example 3.16 contains the HTML and CSS code that produces Figure 3.16.

### Example 3.16: HTML and CSS for two lists with different list-style properties

```
<!DOCTYPE html>
<html>
<head>
<title>Example 3.16</title>
<style type="text/css">
body { padding: 1em; }
ul li { border: 1px #999 solid; padding: .25em; }
lh { font-weight: bold; }
li:before { content: attr(style); }
#l1 { list-style-position: outside; }
#l2 { list-style-position: inside; }
</style>
</head>
<body>
<ul id="l1">
<lh>Outside position</lh>
<li style="list-style-type: none;"></li>
<li style="list-style-type: disc;"></li>
<li style="list-style-type: circle;"></li>
<li style="list-style-type: square;"></li>
</ul>
<ul id="l2">
<lh>Inside position</lh>
<li style="list-style-type: none;"></li>
<li style="list-style-type: disc;"></li>
<li style="list-style-type: circle;"></li>
<li style="list-style-type: square;"></li>
</ul>
</body>
</html>
```

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_173_0.png)

### Figure 3.16: List style positions and list style types

For ordered lists the appropriate list-style-type values are decimal,
decimal-leading-zero, lower-roman, upper-roman, lower-alpha, upper-alpha,
lower-greek, and armenian.

In the ordered list element shown in Example 3.17, each list item is given
one of these ordered values. Figure 3.17 shows the result in a typical browser.

### Example 3.17: HTML and CSS for displaying ordered list style types

```
<!DOCTYPE html>
<html>
<head>
<title>Example 3.17</title>
<style type="text/css">
body { padding: 1em; font-family: sans-serif; }
li:before { content: attr(style); line-height: 1.5em; }
</style>
</head>
<body>
<ol>
<li style="list-style-type: decimal;"><li>
<li style="list-style-type: decimal-leading-zero;"><li>
<li style="list-style-type: lower-roman;"><li>
<li style="list-style-type: upper-roman;"><li>
<li style="list-style-type: lower-alpha;"><li>
<li style="list-style-type: upper-alpha;"><li>
<li style="list-style-type: lower-greek;"><li>
<li style="list-style-type: armenian;"><li>
</ol>
</body>
</html>
```

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_174_0.png)

### Figure 3.17: An ordered list showing eight different style types

There is order even in unordered lists. The list-style-type property sets the type of list as well as the marker used. An ordered list element behaves just like an unordered list element if the list-style-type value is disc, circle, or square. Likewise, an unordered list element behaves just like an ordered list element if its list-style-type value is one of the keywords for an ordered type. Every list has an internal counter that keeps track of the array of list items no matter if the list tag is ul, ol, menu, or dl. If the value of the list-style-type property is one of the sets of numbers or alphabets, the number or letter corresponding to the counter value is used as the marker for that list item. This is illustrated in Figure 3.18, which was generated with the HTML and CSS code shown in Example 3.18. The last list item in the second list illustrates the syntax for using the list-style-image property.

### Example 3.18: HTML and CSS for mixed list-style-type values

```
<!DOCTYPE html>
<html>
<head>
<title>Example 3.18</title>
<style type="text/css">
body { padding: 1em; font-family: sans-serif; }
ol,ul { float: left; margin: auto 1.5em; }
</style>
</head>
<body>
<ol>
<li>This</li>
<li style="list-style-type: circle;">is</li>
<li style="list-style-type: lower-roman;">ans</li>
<li style="list-style-type: square;">ordered</li>
<li>list</li>
</ol>
<ul>
<li>This</li>
<li style="list-style-type: circle;">is</li>
<li style="list-style-type: decimal;">ans</li>
<li style="list-style-type: lower-latin;">UnOrdered</li>
<li style="list-style-image: url(peace.gif);">list</li>
</ul>
</body>
</html>
```

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_176_0.png)

Figure 3.18: Ordered and unordered lists with different list-style-type values

## CSS POSITIONING

HTML elements that are part of the normal content flow in a document are said to have static positioning. But web authors are not required to go with the flow. Any HTML element can be positioned precisely on the browser’s page by setting the CSS positioning properties: position, top, right, bottom, and left.

The position property can have one of four values:

- static This is the default. Normal, floated, and inline elements fill the browser’s window in the same order as presented in the HTML source.
- relative The element’s position is offset by some amount from its static position. The space the element formerly occupied is preserved so that all other document elements keep their original positions.
- absolute The element is removed from the document flow and positioned with respect to an ancestor element. The space the element occupied is closed up, and other HTML elements are repositioned as if the element was never there.
- fixed The element is removed from the document flow and positioned with respect to the browser’s window. Like absolute, the space it occupied is removed, and other elements act as if it never existed.

The top, right, bottom, and left properties determine how far the positioned element is offset from the edges of its containing element. They can be
