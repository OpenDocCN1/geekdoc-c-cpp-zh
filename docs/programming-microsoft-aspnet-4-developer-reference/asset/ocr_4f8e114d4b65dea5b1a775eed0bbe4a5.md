In this case, the leading dot (.) symbol tells jQuery to interpret the following text as a CSS style name.

Finally, a tag-based selector picks up all elements with the specified tag, such as all IMG tags, all DIV tags, or whatever else you specify. In this case, the selector consists of the plain tag name—no leading symbol is required:

```
// Select all IMG elements in the context
$("img")
```

As mentioned, you can also concatenate two or more selectors to form a more specific one.

# Compound Selectors

Concatenation is possible through a number of operators. For example, the white space picks up all elements that satisfy the second selector and are descendants of those matching the first. Here's an example:

```
// Select all anchors contained within a DIV
$("div a")
```

The selector just shown is functionally equivalent to the following jQuery expression:

```
$("div").find("a");
```

Similar to the white space, the > operator selects elements that are direct child elements (and not just descendants) of the elements matched by the first selector:

```
// All anchors direct child elements of a DIV
$("div > a")
```

The preceding selector is functionally equivalent to the following jQuery expression:

```
$("div").children("a")
```

Plain concatenation of selectors results in a logical AND of conditions. For example, consider the following query:

```
$("div.header.highlight")
```

It selects all DIV elements styled using both the class header and class highlight.

The + operator—the adjacent operator—selects sibling elements in the second selector immediately preceded by elements selected by the first selector. Here's an example:

```
// All P immediately preceded by A
$("a + p")
```