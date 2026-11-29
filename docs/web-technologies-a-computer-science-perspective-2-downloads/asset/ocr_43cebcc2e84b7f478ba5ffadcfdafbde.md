In fact, this example illustrates another feature of HTML tables: tables can be recursively nested within tables. The markup that generated Figure 2.18 begins as follows:

```
<table border="1" cellpadding="5">
<tr>
<th>cellspacing</th><th>cellpadding</th><th>Example</th>
</tr>
<tr>
<td>10</td><td>10</td><td>
<td id="nested">
<table border="1" cellspacing="10" cellpadding="10">
<tr>
<td>
<img src="CFP1.png" style="display:block"
alt="Cucumber and Flower Pot" height="86" width="67" />
</td>
<td>
<img src="CFP2.png" style="display:block"
alt="Cucumber and Flower Pot" height="86" width="45" />
</td>
</tr>
</table>
</td>
</tr>
</table>
...
```

Notice that the content of the td element with id value nested (the third element of the second row of the outer table) is another table. This inner table could also contain tables, and so on to any desired depth of recursion.

Finally, you should also observe that each img element in this example assigns a value of display:block to its style attribute. This is required because images are considered inline HTML elements, and such elements by default are displayed with a little bit of space underneath them (allocated for the descenders of certain characters, such as p and q, that display below the baseline of text). The style attribute specification given overrides this default behavior by indicating that the image should be treated as block element for display purposes.

Tables, then, are one way of laying data out on a display. We turn next to an alternative HTML layout mechanism that has some advantages—and disadvantages—compared with the more traditional table concept.

# 2.8 Frames

HTML frames are essentially a means of having several browser windows open within a single larger window. Figure 2.6 is an example of a browser window containing three frames (two on the left and one larger one on the right). Such a window is created by using one or more frameset elements after the heading element, rather than using a body element as all of our previous pages have used. The document type declaration is also different for