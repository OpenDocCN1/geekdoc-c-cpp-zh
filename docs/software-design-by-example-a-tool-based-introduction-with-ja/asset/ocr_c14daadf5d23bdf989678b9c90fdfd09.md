+   1. Authors can define a padding attribute for row and column elements.

+   2. When the node is rendered, that many blank spaces are added on all four sides of the contents.

For example, the HTML <row>text</row> would render as:

```
```
+-----+
|     |
| text|
|     |
+-----+
```
```

where the lines show the outer border of the rendering.

# Drawing borders

+   1. Modify the existing code so that elements may specify border: true or border: false (with the latter being the default). If an element's border property is true, it is drawn with a dashed border. For example, if the border property of row is true, then <row>text</row> is rendered as:

```
```
+-----+
| text|
|     |
+-----+
```
```

+   2. Extend your solution so that if two adjacent cells both have borders, only a single border is drawn. For example, if the border property of col is true, then:

```
```
<row><col>left</col><col>right</col></row>
```
```

is rendered as:

```
```
+-----+-----+
|left |right|
+-----+-----+
```
```