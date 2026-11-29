```
<div class="main">
<img id="logo" src="images/smiley.png" alt="smiley" />
This is some text <br /> that spans two lines
</div>
```

![](bbox=[0.05, 0.11, 0.93, 0.16])

# Example 4.27 Corrected error with floating image

# 4.3.4 Multi-Column Layouts

When more than one element floats in the same direction, they stack horizontally. The first one is the furthest toward the float direction (for example, if all the elements float right, the first one will be the furthest right).

This stacking can be useful for creating pages with multi column layouts. To do this, create multiple divs, each with a float and width attribute. Example 4.28 demonstrates such a multi-column layout. Since the columns float, the paragraph following the columns is given a clear value to make sure it is placed below the columns.

```
<div class="column">
Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
Integer pretium dui sit amet felis.
</div>
<div class="column">
Integer sit amet diam. Phasellus ultrices viverra velit.
</div>
<div class="column">
Beware the Jabberwock, my son!
The jaws that bite, the claws that catch!
</div>
<p id="aftercolumns">
I am the text that follows the columns.
This is some really important text.
You had better read it if you know what's good for you.
</p>
```

```
div, p {
 border: 2px solid black;
}
.column {
 float: right;
 width: 25%;
}
#aftercolumns {
 background-color: yellow;
 clear: both;
}
```