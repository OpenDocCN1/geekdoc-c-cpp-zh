
This function uses a property on itself to determine the necessary adjustment for the coordinates. The first step is to see if the property is defined and, if not, define it. The offset is defined as the negative value of a new element’s top coordinate, essentially setting it to –2 in Internet Explorer and –0 in Firefox and Opera. To figure this out, you are required to create a temporary element, set its position to (0,0), and then call getBoundingClientRect(). The scrollTop of the viewport is subtracted from this value just in case the window has already been scrolled when the method is called. Using this construct ensures that you don’t have to call getBoundingClientRect() twice each time this function is called. Then, the method is called on the element and an object is created with the new calculations.

For browsers that don’t support getBoundingClientRect(), the same information can be gained by using other means. Generally, the difference between the right and the left properties is equivalent to offsetWidth, and the difference between the bottom and the top properties is equivalent to offsetHeight. Furthermore, the left and top properties are roughly equivalent to using the getElementLeft() and getElementTop() functions defined earlier in this chapter. A cross-browser implementation of the function can be created, as shown in the following example:

![](img/aa3758c8bb399783ef1ddf650540c2c3_448_0.png)

```
function getBoundingClientRect(element) {
    var scrollTop = document.documentElement.scrollTop;
    var scrollLeft = document.documentElement.scrollLeft;

    if (element.getBoundingClientRect()) {
        if (typeof arguments.callee.offset != "number"){
            var temp = document.createElement("div");
            temp.style.cssText = "position:absolute;left:0;top:0;";
            document.body.appendChild(temp);
            arguments.callee.offset = -temp.getBoundingClientRect().top -
            scrollTop;
            document.body.removeChild(temp);
            temp = null;
        }

        var rect = element.getBoundingClientRect();
        var offset = arguments.callee.offset;

        return {
            left: rect.left + offset,
            right: rect.right + offset,
            top: rect.top + offset,
            bottom: rect.bottom + offset
        };
    } else {
        var actualLeft = getElementLeft(element);
        var actualTop = getElementTop(element);

        return {
            left: actualLeft - scrollLeft,
            right: actualLeft + element.offsetWidth - scrollLeft,
            top: actualTop - scrollTop,
            bottom: actualTop + element.offsetHeight - scrollTop
        };
    }
}
```

GetBoundingClientRectExample.htm

This function uses the native getBoundingClientRect() method when it's available and defaults to calculating the dimensions when it is not. There are some instances where the values will vary in browsers, such as with layouts that use tables or scrolling elements.

> Because of the use of arguments.callee, this method will not work in strict mode.

## TRAVERSALS

The DOM Level 2 Traversal and Range module defines two types that aid in sequential traversal of a DOM structure. These types, NodeIterator and TreeWalker, perform depth-first traversals of a DOM structure given a certain starting point. These object types are available in DOM-compliant browsers, including Internet Explorer 9+, Firefox, Safari, Opera, and Chrome. There is no support for DOM traversals in Internet Explorer 8 and earlier. You can test for DOM Level 2 Traversal support using the following code:

```
var supportsTraversals = document.implementation.hasFeature("Traversal", "2.0");
var supportsNodeIterator = (typeof document.createNodeIterator == "function");
var supportsTreeWalker = (typeof document.createTreeWalker == "function");
```

As stated previously, DOM traversals are a depth-first traversal of the DOM structure that allows movement in at least two directions (depending on the type being used). A traversal is rooted at a given node, and it cannot go any further up the DOM tree than that root. Consider the following HTML page:

```
<!DOCTYPE html>
<html>
    <head>
        <title>Example</title>
    </head>
    <body>
        <p><b>Hello</b> world!</p>
    </body>
</html>
```

This page evaluates to the DOM tree represented in Figure 12-4.

![](img/aa3758c8bb399783ef1ddf650540c2c3_450_0.png)

## FIGURE 12-4

Any node can be the root of the traversals. Suppose, for example, that the <body> element is the traversal root. The traversal can then visit the <p> element, the <b> element, and the two text nodes that are descendants of <body>; however, the traversal can never reach the <html> element, the <head> element, or any other node that isn't in the <body> element's subtree. A traversal that has its root at document, on the other hand, can access all of the nodes in document. Figure 12-5 depicts a depth-first traversal of a DOM tree rooted at document.

![](img/aa3758c8bb399783ef1ddf650540c2c3_450_1.png)

## FIGURE 12-5

Starting at `document` and moving sequentially, the first node visited is `document` and the last node visited is the text node containing " world!" From the very last text node at the end of the document, the traversal can be reversed to go back up the tree. In that case, the first node visited is the text node containing " world!" and the last one visited is the `document` node itself. Both `NodeIterator` and `TreeWalker` perform traversals in this manner.

## NodeIterator

The `NodeIterator` type is the simpler of the two, and a new instance can be created using the `document.createNodeIterator()` method. This method accepts the following four arguments:

- `root` — The node in the tree that you want to start searching from.
- `whatToShow` — A numerical code indicating which nodes should be visited.
- `filter` — A `NodeFilter` object or a function indicating whether a particular node should be accepted or rejected.
- `entityReferenceExpansion` — A Boolean value indicating whether entity references should be expanded. This has no effect in HTML pages, because entity references are never expanded.

The `whatToShow` argument is a bitmap that determines which nodes to visit by applying one or more filters. Possible values for this argument are included as constants on the `NodeFilter` type as follows:

- `NodeFilter.SHOW_ALL` — Show all node types.
- `NodeFilter.SHOW_ELEMENT` — Show element nodes.
- `NodeFilter.SHOW_ATTRIBUTE` — Show attribute nodes. This can't actually be used because of the DOM structure.
- `NodeFilter.SHOW_TEXT` — Show text nodes.
- `NodeFilter.SHOW_CDATA_SECTION` — Show CDATA section nodes. This is not used in HTML pages.
- `NodeFilter.SHOW_ENTITY_REFERENCE` — Show entity reference nodes. This is not used in HTML pages.
- `NodeFilter.SHOW_ENTITY` — Show entity nodes. This is not used in HTML pages.
- `NodeFilter.SHOW_PROCESSING_INSTRUCTION` — Show PI nodes. This is not used in HTML pages.
- `NodeFilter.SHOW_COMMENT` — Show comment nodes.
- `NodeFilter.SHOW_DOCUMENT` — Show document nodes.
- `NodeFilter.SHOW_DOCUMENT_TYPE` — Show document type nodes.
- `NodeFilter.SHOW_DOCUMENT_FRAGMENT` — Show document fragment nodes. This is not used in HTML pages.
- `NodeFilter.SHOW_NOTATION` — Show notation nodes. This is not used in HTML pages.

With the exception of NodeFilter.SHOW_ALL, you can combine multiple options using the bitwise OR operator, as shown in the following example:

```
var whatToShow = NodeFilter.SHOW_ELEMENT | NodeFilter.SHOW_TEXT;
```

The filter argument of createNodeIterator() can be used to specify a custom NodeFilter object or a function that acts as a node filter. A NodeFilter object has only one method, acceptNode(), which returns NodeFilter.FILTER_ACCEPT if the given node should be visited or NodeFilter.FILTER_SKIP if the given node should not be visited. Since NodeFilter is an abstract type, it's not possible to create an instance of it. Instead, just create an object with an acceptNode() method and pass the object into createNodeIterator(). The following code accepts only <p> elements:

```
var filter = {
    acceptNode: function(node) {
        return node.tagName.toLowerCase() == "p" ?
            NodeFilter.FILTER_ACCEPT :
            NodeFilter.FILTER_SKIP;
    }
};
```

```
var iterator = document.createNodeIterator(root, NodeFilter.SHOW_ELEMENT,
    filter, false);
```

The third argument can also be a function that takes the form of the acceptNode() method, as shown in this example:

```
var filter = function(node) {
    return node.tagName.toLowerCase() == "p" ?
        NodeFilter.FILTER_ACCEPT :
        NodeFilter.FILTER_SKIP;
};
```

```
var iterator = document.createNodeIterator(root, NodeFilter.SHOW_ELEMENT,
    filter, false);
```

Typically, this is the form that is used in JavaScript, since it is simpler and works more like the rest of JavaScript. If no filter is required, the third argument should be set to null.

To create a simple NodeIterator that visits all node types, use the following code:

```
var iterator = document.createNodeIterator(document, NodeFilter.SHOW_ALL,
    null, false);
```

The two primary methods of NodeIterator are nextNode() and previousNode(). The nextNode() method moves one step forward in the depth-first traversal of the DOM subtree, and previousNode() moves one step backward in the traversal. When the NodeIterator is first created, an internal pointer points to the root, so the first call to nextNode() returns the root. When the traversal has reached the last node in the DOM subtree, nextNode() returns null. The previousNode() method works in a similar way. When the traversal has reached the last node in the DOM subtree, after previousNode() has returned the root of the traversal, it will return null.
