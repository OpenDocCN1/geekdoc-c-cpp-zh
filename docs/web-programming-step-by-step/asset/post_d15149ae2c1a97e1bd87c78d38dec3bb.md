
## Embedding Fonts

| Rule | @font-face |
| :--- | :--- |
| Description | Embeds a font in your web page |
| Syntax | @font-face { font-family: "name of font"; src: url(your URL) format("format"); } |

CSS3 includes a new feature for embedding fonts into your web page to make sure that all users can see the page properly in any font you like. First you must locate a font file on the web or upload a font file to the web server with your HTML and CSS files. (One example type of font file is a .ttf TrueType font file as used on Windows.) Then in your CSS document, use the new @font-face rule to tell the page about your font. Once you've defined the new font, you can refer to it elsewhere in your CSS file using the font family name you gave to it. Example 3.23 demonstrates an embedded font named Kimberley being used as the default paragraph font.

```
@font-face {
    font-family: "Kimberley";
    src: url(http://www.princexml.com/fonts/larabie/kimberle.ttf)
    format("TrueType");
}

p {
    font-family: "Kimberley", "Helvetica", sans-serif;
    font-size: 1.5em;
}
```

**Hello, world! This is a paragraph.**

### Example 3.23 Embedded font

Keep in mind that older web browsers won't understand the @font-face rule, so it is still an important practice to give a list of fall-back fonts as shown in the example. If the user's browser doesn't support @font-face or cannot successfully load the kimberle.ttf file, it will fall back to Helvetica or the default sans-serif font available on the system.

## 3.2.2 Text Properties

| CSS property | Description | Values |
| :--- | :--- | :--- |
| text-align | alignment of inline content | left, center, right, justify |
| text-decoration | underline, etc. | underline, overline, line-through, blink, none |
| text-indent | indent first line | a size (px, pt, %, em) |
| text-overflow | how to handle too-long text | clip, ellipsis, ellipsis-word |
| text-shadow | a "drop shadow" next to text | two distances (px, pt, %, em) plus an optional shadow color |
| text-transform | modify text's capitalization | capitalize, uppercase, lowercase |
| line-height | vertical size of each line | a size (px, pt, %, em) |
| letter-spacing | horizontal gap between letters | a size (px, pt, %, em) |
| word-spacing | horizontal gap between words | a size (px, pt, %, em) |

CSS has other properties to affect the appearance of text. Example 3.24 shows a piece of code that sets several text properties (though unfortunately a printed textbook cannot display blinking text, so the word "complete" appears solid in the output shown). Notice that the first line is indented 5em and subsequent lines are not.

```
<p>
Strike me down with all of your hatred and
<br /> your journey towards the dark side
will be <strong>complete</strong>.
</p>

p {
  text-align: justify;
  text-decoration: underline;
  text-indent: 5em;
}
strong {
  text-decoration: blink;
}
```

Strike me down with all of your hatred and your journey towards the dark side will be complete.

### Example 3.24 Text properties

The text decoration of none is useful for removing a decoration from an element that would otherwise have one. The most common example of this is to remove the underline from links. For example, the word "MySpace" in Example 3.25 isn't underlined, but it still links to myspace.com:

```
<p>
OMG, check out my page on
<a href="http://www.myspace.com/">MySpace</a>, bro!
</p>
```

```
a {
text-decoration: none;
}
```

OMG, check out my page on MySpace, bro!

### Example 3.25 Link without decoration

Example 3.26 demonstrates some other text properties for adjusting spacing and line height.

```
p {
letter-spacing: 0.25em;
line-height: 1.5em;
word-spacing: 3em;
}
```

Strike me down with all of your hatred and your journey towards the dark side will be complete.

### Example 3.26 More text properties

In the late '90s, a lot of web developers put blinking text into their web pages to emphasize certain text. (HTML even has a now-deprecated blink tag, perhaps the most shameful tag in the whole language.) The collective users of the internet have decided that blinking text is dreadful and annoying. It's like writing an email IN ALL UPPERCASE LETTERS: You just shouldn't do it. The W3C isn't exactly enamored with blinking text themselves. Their web accessibility guidelines say, "If blinking content ... is used, provide a mechanism for stopping the blinking." So we recommend not using blinking text unless your page is reporting a natural disaster. Maybe not even then.

**Don't Be a Newb**
Avoid blinking text

## 3.2.3 Background Properties

| CSS property | Description | Values |
| :--- | :--- | :--- |
| background-color | color to fill background | a color (name, RGB, or hex) |
| background-image | image to place in background | url(image URL) |
| background-position | placement of background image | two tokens for x/y as top, bottom, left, right, center, or a size (px, pt, %, em) |
| background-size | scaling of background image | a size (px, pt, %, em), cover, or contain |
| background-repeat | whether image should be repeated | repeat (default), repeat-x, repeat-y, or no-repeat |
| background-attachment | whether image scrolls with page | scroll (default), fixed |
| background | shorthand to set all values | ... |

There are several CSS properties for setting backgrounds behind elements. The background image is given as a URL of an external image file specified inside a url() wrapping. The URL can be a full absolute path or just a file name; if it is only a file name, the browser will look in the same folder that contains the web page and CSS data itself. Example 3.27 shows a basic example that sets a background on the entire page body.

```
body {
  background-image: url(smiley.png);
}
```

![](img/b9238616310716971170a44e5b96fc70_83_0.png)

### Example 3.27 Background image

You can specify additional properties to control how the background image is displayed. Example 3.28 shows a background image that has been repositioned, resized, and caused to repeat in a tiled fashion only horizontally and not vertically.

```
body {
  background-image: url(smiley.png);
  background-position: bottom right;
  background-repeat: repeat-x;
  background-size: 25px;
}
```

![](img/b9238616310716971170a44e5b96fc70_83_1.png)

### Example 3.28 Background image with additional properties

## 3.2.4 List Properties

Each type of list has a default appearance: an unordered list uses solid filled round bullets on each list item, and an ordered list gives numbers to each list item. But you can change the style of numbering or bullets on a list by setting its list-style-type CSS property.

| Property | list-style-type |
| :--- | :--- |
| Description | Style of bullets or numbering in a list |
| Value | none no marker |
| | disc (default for a ul) a filled circle |
| | circle, square a hollow circle or filled square |
| | decimal (default for an ol) 1, 2, 3, ... |
| | decimal-leading-zero 01, 02, 03, ... |
| | lower-roman i, ii, iii, iv, v, ... |
| | upper-roman I, II, III, IV, V, ... |
| | lower-alpha a, b, c, d, e, ... |
| | upper-alpha A, B, C, D, E, ... |
| | lower-greek Alpha, Beta, Gamma, ... |
| | hebrew, armenian, georgian, hiragana, katakana, ... |

Example 3.29 demonstrates an ordered list with lowercase Roman numerals. The amount a list will be indented is determined by its left padding, which we'll discuss in the next chapter.

```
<p>The worst prequel episodes ever:</p>
<ol>
  <li>The Phantom Menace</li>
  <li>Attack of the Clones</li>
  <li>Revenge of the Sith</li>
</ol>
ol {
  list-style-type: lower-roman;
}
```

The worst prequel episodes ever:

- i The Phantom Menace
- ii Attack of the Clones
- iii Revenge of the Sith

### Example 3.29 List type styling

## 3.2.5 Table Properties

HTML tables can also be styled using CSS. In this section we use the CSS font and color properties in addition to table-specific CSS properties (e.g., `caption-side`) and two new HTML elements, `col` and `colgroup`, to alter the appearance of tables.

| Property | caption-side |
| :--- | :--- |
| Description | Sets the position of the table caption |
| Value | top (default), bottom, left, right |

To alter the appearance of all table content (captions, rows, and cells), we can add styling using the `table` selector. Example 3.30 uses the `table` selector to style all text in the "Beverage Caffeination" table to have a 14px Comic Sans MS font. You can add styles to specific elements within a table with CSS as well. By default, captions have a `font-weight` of `normal`, but in Example 3.30 we have given our `caption` a bold `font-weight`. The `tr` selector styles all elements within a row, headers and cells inclusive (as shown in Example 3.30 Table styling by using the `tr` selector to give row header text a blue `color`). To style table headers and table cells you can use the `th` and `tr` selectors. In Example 3.30, the headers are italicized and underlined (headers have a `font-weight` of `bold` and a centered alignment by default) and regular table cell contents have a yellow `background-color` and are aligned to the right (the default text alignment of table cells is to the left). Example 3.30 has also used the `caption-side` property to move the caption "Beverage Caffeination" to the left of the table.

```
table {
  caption-side: left;
  font: 14px "Comic Sans MS";
}

caption {
  font-size: 18px;
  font-weight: bold;
}

tr {
  color: blue;
}

th {
  font-style: italic;
  text-decoration: underline;
}

td {
  background-color: yellow;
  text-align: right;
}
```

![](img/b9238616310716971170a44e5b96fc70_85_0.png)

### Example 3.30 Table styling
