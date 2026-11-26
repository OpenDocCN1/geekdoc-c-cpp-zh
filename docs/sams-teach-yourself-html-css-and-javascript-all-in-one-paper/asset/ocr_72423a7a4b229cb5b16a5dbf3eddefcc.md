For example, the common pseudoclasses for the <a> tag are link, visited, hover, and active. You can remember them with the mnemonic “Love-Hate”—LV (love) HA (hate), if you choose.

+   - a:link describes the style of a hyperlink that has not been visited previously.
+   - a:visited describes the style of a hyperlink that has been visited previously and is present in the browser’s memory.
+   - a:hover describes the style of a hyperlink as a user’s mouse hovers over it (and before it has been clicked).
+   - a:active describes the style of a hyperlink that is in the act of being clicked, but has not yet been released.

For example, let’s say you want to produce a link with the following styles:

+   - A font that is bold and Verdana (and not underlined, meaning it has no text decoration)
+   - A base color that is light blue
+   - A color of red when users hover over it or when they are clicking it
+   - A color of gray after users have visited it

Your style sheet entries might look like the following:

```
a {
  font-family: Verdana, sans-serif;
  font-weight: bold;
  text-decoration: none;
}
a:link {
  color: #6479A0;
}
a:visited {
  color: #CCCCCC;
}
a:hover {
  color: #E03A3E;
}
a:active {
  color: #E03A3E;
}
```

> NOTE
> The colors in this example are indicated by their hexadecimal values, which you will learn about in Chapter 8.

Because the sample link will be Verdana bold (and not underlined) regardless of the state it is in, those three property and value pairs can reside in the rule for the a selector. However, because each pseudoclass must have a