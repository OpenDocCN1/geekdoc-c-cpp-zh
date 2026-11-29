
![](img/c6d57da9075e1512a2e36abf96b9b0f2_277_0.png)

FIGURE 5.8 Alert box produced by TreeOutline.html.

known exceptions. In this code, I wanted to use the named constant Node.ELEMENT_NODE to test the nodeType of each Node in the document tree. However, IE6 does not define a Node property of the window object, so this named constant (and several others) are not available in IE6. To handle this deviation from the standard, I created a local variable elementType and assigned it either the named constant's value if the browser defines the Node property or the numeric value (from Table 5.3) equivalent to this constant otherwise. (Recall from Chapter 4 that when evaluating the statement

```
var elementType = window.Node ? Node.ELEMENT_NODE : 1;
```

JavaScript will automatically cast the expression window.Node to Boolean, producing the value false if Node is not a property of window and true if the value of Node is of type Object).

### 5.5.2 Example: List Reordering

As an example of how some of the tree-modifying methods of Table 5.4 can be used, assume that we would like to display a list in the browser that can be reordered by the user. Specifically, if the user clicks on a list item, then it will be swapped with the item below it in the list (nothing happens if the last item in the list is clicked). For example, if the user clicks on the first item in the list of Figure 5.9, then the browser content should become that shown in Figure 5.10. (Not your standard web page, is it?)

We can accomplish this by writing a single JavaScript function switchItems() and calling this function from the onclick attribute of each li element in the list (Figure 5.11).

![](img/c6d57da9075e1512a2e36abf96b9b0f2_278_0.png)

FIGURE 5.9 Initial rendering of ListReOrder.html.

The JavaScript code implementing the switchItems() function is given in Figure 5.12. There are just two steps. First, we search through the linked list of nodes that are siblings of the Node corresponding to the list item that was clicked. We perform this search by using the nextSibling property until we find the Node for the list following the one clicked. Second, we remove the Node for the list item following the one clicked from the document tree and reinsert this node before the Node for the clicked item. If no list item follows the clicked item (as indicated by a null value for nextSibling at some point in the sibling chain), then we leave the document tree unchanged. If this function does change the tree, the browser will automatically update what it displays accordingly.

### 5.5.3 The document Node

As hinted at in Table 5.3, technically the document object itself is considered to be a DOM tree node (with nodeType 9, DOCUMENT_NODE) and therefore also has all of the properties and methods listed in Table 5.2 and Table 5.4. In fact, while the html element is the root of an HTML document, in the DOM the document object is treated as the root of the Node tree: it is the parent of the html Element instance, while its own parentNode value is null. Thus, document provides a parent for nodes representing markup outside the html element, such as comments or the document type declaration (which has a nodeType value of Node.DOCUMENT_TYPE_NODE).

In addition to the properties it has by virtue of being a node, the document object has a number of additional properties. We have already mentioned one of

![](img/c6d57da9075e1512a2e36abf96b9b0f2_278_1.png)

FIGURE 5.10 Rendering of ListReOrder.html after user clicks the first list item.

```
<ol>
<li onclick="switchItems(this);">First element of ordered list.</li>
<li onclick="switchItems(this);">Second element.</li>
<li onclick="switchItems(this);">Third element.</li>
</ol>
```

FIGURE 5.11 HTML markup from ListReOrder.html of a list containing clickable items.

### 5.5.4 Element Nodes

Nodes of type ELEMENT_NODE (1) are instances of the Element host object, and like document have certain properties in addition to those belonging to Node. The one nonmethod property unique to Element is tagName, which is in essence just another name for the nodeName property. Some key methods of Element are listed in Table 5.6.

```
// ListReOrder.js
// Switch item in an ordered list with
// the item following it, if there is one.
function switchItems(itemNode) {
  // Work around browsers that don't support Node
  var elementType = window.Node ? Node.ELEMENT_NODE : 1;
  // Locate the item following itemNode, skipping
  // over any non-Element nodes (white space, comments,
  // etc.). The XHTML DTD only allows li elements
  // as content of an ol, so any Element following
  // itemNode should be an li. But we'll test the nodeName
  // property just to be safe.
  var nextItem = itemNode.nextSibling;
  while (nextItem &&
      (nextItem.nodeType != elementType &&
       (nextItem.nodeName.toLowerCase() != "li"))) {
    nextItem = nextItem.nextSibling;
  }
  // If there is a next item, remove it and re-insert
  // it before itemNode
  if (nextItem) {
    itemNode.parentNode.removeChild(nextItem);
    itemNode.parentNode.insertBefore(nextItem, itemNode);
  }
  return;
}
```

FIGURE 5.12 JavaScript code implementing the switchItems function.

### TABLE 5.5 Some Properties of the document Object

| Property | Value |
|---|---|
| doctype | An Object representing the document type declaration, if present, or null if not. Key properties are publicId and systemId, which are String values corresponding to the declaration's public and system identifiers, respectively. |
| title | String representing the content of the title element (can be modified). |
| body | Object representing the body element of the document. |
| cookie | String representing the cookies associated with the current document; see Chapter 6 for more on cookies. |
| URL | String representing absolute URI for the document (read-only). |
| domain | String representing domain portion of URL, or null if a domain name is not available (read-only). |
| referrer | If this document was loaded because a hyperlink was clicked, this String is the URI of the page containing the hyperlink. Otherwise, it is the empty string. |
| createElement(String) | Given argument representing an element type name (such as div), returns an Element instance corresponding to the specified element type. |
| createTextNode(String) | Returns a Text instance containing the given String as its data value. |
| getElementById(String) | Given argument corresponding to the value of the id attribute of an element, returns that Element instance, or returns null if no document element has the specified id attribute value. |
| getElementsByTagName(String) | Given a String value representing an element type name, returns a “collection” (essentially an array) of Element instances corresponding to each element in the document having the given element type name. |

### 5.5.5 Text Nodes

Instances of the Text DOM object are used to represent character data, that is, anything in the HTML document that is not markup. The nodeType for these elements is Node.TEXT_NODE (3). The primary property of Text instances is data, which is the text represented by the Text node. Assigning a value to this property changes the corresponding text content displayed by the browser.

There is no guarantee that the character data content of an element will be placed in a single Text node; instead, the Element node may have several Text nodes that are siblings of one another. The normalize() method of Node can be used to modify subtrees so that this does not occur; see Exercise 5.14.

### 5.5.6 Example: Collapsible Elements

To illustrate the potential utility of the document, write, Element, and Text properties and methods listed in the preceding subsections, let's write a function that can be used to make elements of a web page collapsible. To see what I mean by “collapsible,” consider
