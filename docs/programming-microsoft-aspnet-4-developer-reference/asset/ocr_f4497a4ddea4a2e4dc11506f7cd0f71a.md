# Manipulating the DOM

The standard DOM provides a rich set of methods to create HTML trees dynamically. It turns out, however, that in nearly all browsers the performance of native DOM objects is poor compared to using the innerHTML property, which is not officially part of the DOM standard. While functions and objects to neatly compose a piece of HTML are great things to have, the ability to select a plain chunk of HTML and get the resulting DOM tree is even more compelling. In jQuery, you find an API that supports both approaches.

# Creating a DOM Tree

The simplest way to create a new DOM tree in jQuery consists of passing an HTML string to the jQuery (or $) function, as shown here:

```
// Represents a DOM tree with a UL list and two child LI elements
$("<ul><li>One</li><li>Two</li></ul>");
```

You can also indicate style information, event handlers, and set attributes. The following example returns a DIV element with some inner text, a CSS class, and a click handler:

```
$("<div />", {
    class: "panel",
    text: "Click me!",
    click: function() {
        $(this).toggleClass("extra");
    }
});
```

The DOM you created in this way is not part of the page yet. To add it to the existing page DOM, an additional step is required.

# Adding Elements to the DOM

The jQuery library defines a bunch of functions to insert the DOM tree resulting from a piece of HTML somewhere in the existing DOM. The following code shows how to insert a dynamically created image after each element in the wrapped set. The wrapped set includes all LI child elements of a UL element identified by name:

```
$("#ShoppingList li").after("<img src=\"tick.jpg\" />");
```

The function after inserts the DOM tree (specified via plain HTML text) after any matching element in the set. Other available functions are before, prepend, and append. The function prepend puts the DOM before the inner text of matching elements, whereas the function append puts the DOM right after the inner text of matching elements.