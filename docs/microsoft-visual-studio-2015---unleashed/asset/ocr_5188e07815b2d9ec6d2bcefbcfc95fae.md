traversing the DOM via child nodes of an element, sibling nodes, and going back to parent nodes if needed.

![](bbox=[0.11, 0.11, 0.88, 0.67])

FIGURE 18.3 The DOM as a visual tree.

# Accessing Elements (and Subnodes)

You use the many methods of the document object to access the items in the DOM tree. The method you should use depends on how you intend to access the node. You might query the DOM for a single element (getElementById), or you might be searching for a group of elements (getElementByTagName). Once you have a node, you can use other methods to traverse its child/sibling nodes. Let's look at a few examples.