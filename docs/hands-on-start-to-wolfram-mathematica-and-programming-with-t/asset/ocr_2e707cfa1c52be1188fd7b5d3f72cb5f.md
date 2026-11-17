```
Grid[{
 {"Image", [image]},
 {"Color space", "RGB"},
 {"Dimensions", "{1080,720}"}
 }, Alignment -> Left, Frame -> True, Dividers -> All]
```

| Image | |
|---|---|
| Color space | RGB |
| Dimensions | {1080,720} |

Grid has many options to change the final appearance of a grid. You can change the background colors of elements (individually, for entire rows or columns, or for alternating rows and columns), draw borders around elements to highlight items, have elements that span multiple columns and so on. The list is too long to explain here, but the documentation for Grid is extensive and has many examples of how to apply these options.

It can be useful to wrap the Style command around a Grid command if the grid contains a great deal of text. This is an easy way to apply styling specifications for all the text in a grid instead of setting the style for each piece of text individually.