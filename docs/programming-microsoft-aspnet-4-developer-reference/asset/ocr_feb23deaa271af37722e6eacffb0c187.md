| Filter | Description |
|---|---|
| :nth-child(expression) | Returns all child elements of any parent that match the given expression. The expression can be an index or a math sequence (for example, 3n+1), including standard sequences such as odd and even. |
| :first-child | Returns all elements that are the first child of their parent. |
| :last-child | Returns all elements that are the last child of their parent. |
| :only-child | Returns all elements that are the only child of their parent. |

A particularly powerful filter is *nth-child*. It supports a number of input expressions, as shown here:

```
:nth-child(index)
:nth-child(even)
:nth-child(odd)
:nth-child(expression)
```

The first format selects the *n*th child of all HTML elements in the source selector. All child elements placed at any odd or even position in a 0-based indexing are returned if you specify the *odd* or *even* filter instead.

Finally, you can pass the *nth-child* filter a mathematical sequence expression, such as *3n* to indicate all elements in a position that are a multiple of 3. The following selector picks up all rows in a table (labeled *Table1*) that are at the positions determined by the sequence 3n+1— that is, 1, 4, 7, and so forth:

```
$table1 tr:nth-child(3n+1)
```

Table 21-3 lists expressions used to filter elements by content.

| Filter | Description |
|---|---|
| :contains(text) | Returns all elements that contain the specified text |
| :empty | Returns all elements with no children |
| :has(selector) | Returns all elements that contain at least one element that matches the given selector |
| :parent | Returns all elements that have at least one child |

As far as content filters are concerned, you should note that any text in an HTML element is considered a child node. So elements selected by the *empty* filter have no child nodes and no text as well. An example is the `<br />` tag.

A popular and powerful category of filters are attribute filters. Attribute filters allow you to select HTML elements where a given attribute is in a given relationship with a value. Table 21-4 lists all attribute filters supported in jQuery.