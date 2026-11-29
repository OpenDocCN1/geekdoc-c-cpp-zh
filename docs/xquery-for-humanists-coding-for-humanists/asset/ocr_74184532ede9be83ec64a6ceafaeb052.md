Now, let's dive into the fun stuff, the expressions you can put in the query body!

# 5.2 Enclosed Expressions and Curly Braces

How would we insert the results of our earlier Nashville `fn:concat()` function into our `<placeName>` element? We could try inserting the function right in between the open and close tags of the element, but we would be sorely disappointed. Let's try it and see anyway:

```
xquery version "3.1";

declare namespace tei = "http://www.tei-c.org/ns/1.0";

<placeName xmlns="http://www.tei-c.org/ns/1.0">
fn:concat("Nashville", ", ", " ", "TN")
</placeName>
```

This query still returns a TEI `<placeName>` element, but the content isn't quite what we expected. It includes the parts of the XQuery we had hoped would be interpreted—the part starting with `fn:concat` (all the way to the close parenthesis)! In order to tell the XQuery processor to interpret the `fn:concat()` function, rather than treat it as a literal string, we need to enclose the function in curly braces (`{ }`). With this crucial insight in hand, let's add curly braces around the function:

```
xquery version "3.1";

declare namespace tei = "http://www.tei-c.org/ns/1.0";

<placeName xmlns="http://www.tei-c.org/ns/1.0">
{ fn:concat("Nashville", ", ", " ", "TN") }
</placeName>
```

This returns the expected result: