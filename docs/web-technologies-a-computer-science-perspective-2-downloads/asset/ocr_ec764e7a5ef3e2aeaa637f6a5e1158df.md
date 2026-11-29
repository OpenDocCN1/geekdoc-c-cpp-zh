least two parts: an axis name followed by two colons (::) and a node test. In this example, child is the axis name and message is the node test.

The axis name in a location step can be thought of as specifying a “direction” in which the XPath-processing software should search relative to its current context node. The child axis, for example, says that we are going to look at the nodes that are immediate descendants of the context node. Some commonly used axis names are given in Table 7.2. With the exception of attribute, each of these axis names corresponds to a list of element, text, and/or comment nodes (and possibly some other, less common nodes that I won’t cover here). The attribute axis corresponds to a list of nodes representing the attribute name-value pairs for the context node (assuming that node is an element node).

The node test portion of a location step is generally one of two types. The node test in the location step child::message is a name test, which consists of specifying a qualified name that represents an element type name (or attribute name in the case of the attribute axis). Only those nodes having the specified name are selected for inclusion in the list representing the value of the XPath expression. In addition, an asterisk (*) may be used as the name test, which means that all element (or, for the attribute axis) nodes on the axis are included in the node list. The other common node test is a node-type test: some standard node-type tests are text(), comment(), and node(), which select nodes representing character data, comments, or any type, respectively. So the XPath location step expression

```
descendant::text()
```

evaluates to a list of all of the text nodes that are descendants of the context node, while

```
descendant::node()
```

# TABLE 7.2 Some XPath 1.0 Axis Names

| Name | Relationship with Context Node |
| :--- | :--- |
| self | The context node itself |
| child | Any immediate descendant |
| descendant | Any proper descendant |
| descendant-or-self | Any descendant, including the context node itself |
| parent | Immediate ancestor |
| ancestor | Any proper ancestor, including the document root (unless the context node is the document root) |
| ancestor-or-self | Any ancestor, including the context node itself |
| preceding-sibling | Any sibling of the context node that precedes the context node in the document |
| following-sibling | Any sibling of the context node that follows the context node in the document |
| attribute | Any attribute defined for the context node |