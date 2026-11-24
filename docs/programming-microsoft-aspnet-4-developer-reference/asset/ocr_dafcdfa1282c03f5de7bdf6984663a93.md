The ~ operator—the next operator—is similar to + except that it selects sibling elements just preceded by others. Here's an example:

```
// A11 P preceded by A
$("a ~ p")
```

By using the comma, instead, you return the union of elements queried by multiple selectors. In terms of operations, the comma represents a logical OR of selectors. The next example, in fact, picks up elements that are either A or P:

```
// A11 A and a11 P
$("a, p")
```

Beyond simple operators, you have filters. A filter is a jQuery-specific expression that contains some custom logic to further restrict the selected elements.

# Predefined Filters

Selectors can be further refined by applying filters on position, content, attributes, and visibility. A filter is a sort of built-in function applied to the wrapped set returned by a basic selector. Table 21-1 lists positional filters in jQuery.

| Filter | Description |
| :--- | :--- |
| :first | Returns the first DOM element that matches |
| :last | Returns the last DOM element that matches |
| :not(selector) | Returns all DOM elements that do not match the specified selector |
| :even | Returns all DOM elements that occupy an even position in a 0-based indexing |
| :odd | Returns all DOM elements that occupy an odd position in a 0-based indexing |
| :eq(index) | Returns the DOM element in the wrapped set that occupies the specified 0-based position |
| :gt(index) | Returns all DOM elements that occupy a position in a 0-based indexing greater than the specified index |
| :lt(index) | Returns all DOM elements that occupy a position in a 0-based indexing less than the specified index |
| :header() | Returns all DOM elements that are headers, such as H1, H2, and the like |
| :animated() | Returns all DOM elements that are currently being animated via some functions in the jQuery library |

Table 21-2 lists all filters through which you can select elements that are child elements of a parent element.