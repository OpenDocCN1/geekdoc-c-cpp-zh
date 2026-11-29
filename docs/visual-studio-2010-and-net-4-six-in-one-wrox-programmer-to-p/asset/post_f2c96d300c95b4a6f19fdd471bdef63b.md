
## "Hello, World" with jQuery

To get closer to jQuery, let's have a look at how a “Hello, World” sample can be written with this library. Listing 20-27 shows a sample where you can click a link to get a message popped up on the screen.

### LISTING 20-27: jQueryHello.html

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Hello from jQuery sample</title>
<script type="text/javascript"
src="http://ajax.microsoft.com/ajax/beta/0911/Start.js"></script>
<script type="text/javascript">
Sys.require(
[Sys.scripts.Templates, Sys.scripts.jQuery]
);
</script>
<script type="text/javascript">
function pageLoad() {
$("a").click(function (event) {
alert("Hello from jQuery!");
event.preventDefault();
});
}
</script>
</head>
<body>
<a href="#">Click here for a welcome message!</a>
</body>
</html>
```

Code file [jQueryHello.html] available for download at Wrox.com

The sample uses the script loader mechanism you learned about in Chapter 19. The body of this HTML file contains a link (<a> element). When the page is loaded, the pageLoad function runs and defines the code to handle the event when the link is clicked.

The $(‘a’) represents the jQuery function with the ‘a’ expression (the $ function is an alias for jQuery). The jQuery function is the root of jQuery library, defined as follows:

```
var jQuery = window.jQuery = window.$ = function( selector, context ) {
    return new jQuery.fn.init( selector, context );
};
```

So, $("a") takes a selector and returns a wrapped array of HTML elements, called a _wrapped set_.
In this case, it will return the DOM object represented by the <a> element in the page. The click
method of the jQuery object takes a callback to a function to be called when the object behind the
selector is clicked.

As a result, the following code runs when you click the link:

```
alert("Hello from jQuery!");
event.preventDefault();
```

The alert method displays the "Hello" message. The event.preventDefault() function is also
called to prevent the default event handler method from running.

The previous script could be written in a more verbose form like this:

```
function pageLoad() {
    jQuery("a").click(onClick);
}
function onClick(event) {
    alert("Hello from jQuery!");
    event.preventDefault();
}
```

## jQuery Library and jQuery Object

The word "query" in the library's name tells exactly its essence. It refers to running queries over the
DOM of the page. Your tools to query and find elements within the DOM are quite limited when
you are using the standard methods of the document's DOM elements. For example, you can obtain
the element by its identifier:

```
var elem = document.getElementById("dataTable");
```

Unlike in ASP.NET, in the HTML DOM, multiple elements can share the same ID. If a set of
elements match the identifier passed, then method getElementById would only return the first
matching element, while getElementsByName would return the whole collection.

jQuery is much more powerful. It provides an amazing interface for selecting DOM elements in a
fashion that resembles querying data in SQL rather than obtaining elements by identifiers. The root
object of the library (also named jQuery) is not just for querying DOM objects. It has functionality
that goes far beyond this:

- jQuery is chainable. The jQuery object itself, as well as most of the functions and filters,
  return a jQuery object. The returned object contains the original wrapped set as modified
  by the function itself.

- jQuery provides an abstract eventing model that allows cross-browser compatibility. You
  can trigger events programmatically, and you have about a dozen helper methods to simplify
  the binding of handlers to common events.

- Through the jQuery object, you can access the built-in engine for visual effects. In the library, you find an effective engine for building custom animations, plus a few facilities for quickly implementing common effects such as fading and sliding.

- jQuery has strong Ajax support (based on the ajax function), through which you can control all aspects of a web request.

- Most nontrivial JavaScript code uses some kind of client-side cache. You do not have to create your own, because jQuery provides one.

## Selectors and Filters

Just as the `WHERE` clause is the key for a SQL statement to select records matching specified conditions, selectors and filters are the essence of jQuery to access DOM elements. With selectors, you can position to specific elements in the DOM. Filters specify additional conditions to include or exclude the element in the wrapped set as the result of the jQuery operation.

The `jQuerySelectors.htm` file in the `jquerySamples` project contains several sample queries. This file contains a table with bulleted lists in each cell, as shown in Figure 20-30.

![](img/82380937858cf194794c233587bd3c1e_1006_0.png)

FIGURE 20-30: jQuerySelectors.htm in action

Each button at the bottom of the page represents an operation based on a jQuery wrapped set. For example, the “First Album to Red” button changes the first `<li>` item in the page to have a red color with the following script:

```
function firstToRed() {
    $("li:first").addClass("red");
}
```

In this sample, `li` is a selector (“select all `li` elements in the page”), and `:first` is a filter (“select the first item from the selector”). The combination of them results in “select the first `li` item in the page.” The `addClass` is a jQuery method that adds the specified CSS class to the items in the wrapped set.

There are several selectors, as shown in Table 20-11.

### TABLE 20-11: Selectors Supported by jQuery

| SELECTOR | DESCRIPTION |
|---|---|
| #id | Returns the first element, if any, in the DOM with a matching id attribute. |
| element | Returns all elements with a matching *element* name. |
| .class | Returns all elements with a matching CSS *class*. |
| * | Returns all elements in the page. |
| selector1, ..., selectorN | Applies all given basic selectors, and returns the combined results. |
| parent > child | Given a selector, returns the collection of all child elements that match the child selector. |
| ancestor descendant | Given an ancestor selector, returns the collection of all descendant elements that match the descendant selector. The descendant does not have to be a child of the ancestor. It can be a grandchild or even a more derived element in the hierarchy. |
| prev + next | Given a selector, returns the collection of all sibling elements that match the *next* selector and are located next to the *prev* selector. |
| prev ~ sibling | Given a selector, returns the collection of all sibling elements that match the *sibling* selector and follows the *prev* selector. |

Most queries selectors are composed with filters. Table 20-12 summarizes the filters you can use in jQuery.

### TABLE 20-12: Filters in jQuery

| FILTER | DESCRIPTION |
|---|---|
| :first | Returns the first element of the selected collection of elements. |
| :last | Returns the last element of the selected collection of elements. |
| :not(selector) | Filters out all elements matching the specified *selector*. |
| :even | Returns all even elements in the selected collection. |
| :odd | Returns all odd elements in the selected collection. |
| :nth-child(expr) | Returns all child elements of any parent that match the given expression. The expression can be an index or a math sequence (for example, 4n+3), including standard sequences (such as odd and even). |
| `:first-child` | Returns all elements that are the first child of their parent. |
| `:last-child` | Returns all elements that are the last child of their parent. |
| `:only-child` | Returns all elements that are the only child of their parent. |
| `:contains(text)` | Returns all elements that contain the specified text. |
| `:empty` | Returns all elements with no children. (Text is considered a child node.) |
| `:has(selector)` | Returns all elements that contain at least one element that matches the given selector. |
| `:parent` | Returns all elements that have at least one child. (Text is considered a child node.) |
| `:hidden` | Returns all elements that are currently hidden from view. Input elements of type "hidden" are added to the list. |
| `:visible` | Returns all elements that are currently visible. |

Let’s take a look at a few examples. The jQuerySelectors.html file has a sample that marks all albums containing “Tubular Bells” in their titles. This operation is carried out with the following code snippet:

```
function markTubularBells() {
    $("ul li:contains('Tubular Bells')").attr("class", "item red");
}
```

This query takes all ul elements and then all of their li descendants that contain “Tubular Bells” in their text. The attr method sets their class attribute to “item red” that changes their font color to red. Because li elements are always descendants of ul elements, you could simply write the query as follows:

```
$("li:contains('Tubular Bells')")
```

Because of the parent-child relationship between ul and li, the following expression also works:

```
$("ul > li:contains('Tubular Bells')")
```

The :nth-child filter is very powerful. You can mark every third album within an era represented by a table cell with the following function:

```
function thirdToGreen() {
    $("li:nth-child(3n)").attr("class", "item green");
}
```

Here the 3n argument of :nth-child refers to “every third.”
