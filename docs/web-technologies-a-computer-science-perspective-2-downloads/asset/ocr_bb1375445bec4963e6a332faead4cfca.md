```
<?xml version="1.0" encoding="UTF-8"?>
<html xmlns="http://www.w3.org/1999/xhtml"><head><title>
RStoXHTML
</title></head><body><h1>www.example.com
RSS Feed Links:
</h1><ul><li>Announcing a Sibling Site!</li>
<li>We're Up!</li></ul></body></html>
```

FIGURE 7.18 XHTML output produced by the preceding XSL transformation. There are only six lines in the output; the last line (starting with </h>) has been broken into two lines for readability.

begins by attempting to match one of the two template rule patterns to the document source document root. Each match attempt, in turn, will set the context node to the document root and evaluate the pattern expression. The first pattern evaluates to the rss node, while the second evaluates to an empty list (no item is a child of the document root). Since neither of these lists contains the document root (the node we are attempting to match), both matches fail. Thus, the for each templateRule loop of applyTemplates() completes execution without finding a match.

However, since the source document root has child nodes, the XSLT processor will automatically recurse, attempting to find template rule parent matches to each of the children of the document root. Each matched child, if any, will generate a child subtree of the document root in the result tree.

One of the children of the source document root is the rss node. When the applyTemplates() attempts to match the /rss pattern with this node, it will succeed. This will lead to the template associated with the first template rule being instantiated. The value of element within this template will be replaced as before by a value obtained by evaluating the expression channel/title with context node set to the rss node (since this was the node matched).

![](bbox=[0.1, 0.6, 0.9, 0.85])

FIGURE 7.19 Illustration of recursive construction of result tree element structure from template instantiation. Source nodes in boxes were matched by template rules, producing result structure indicated by triangles.