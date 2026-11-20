| Method/Field | Description |
| :--- | :--- |
| Node getLastChild() | Gets the last child of this node. |
| int getNodeType() | Gets an int that indicates the type of the node. The value can be one of the fields listed later in this table. |
| String getNodeValue() | Gets the value of this node, if the node has a value. |
| Node getNextSibling() | Gets the next sibling node. |
| Node getPrevSibling() | Gets the preceding sibling node. |
| boolean hasChildNodes() | Determines whether the node has any child nodes. |
| Field | Description |
| ATTRIBUTE_NODE | The node is an attribute node. |
| CDATA_SECTION_NODE | The node has content data. |
| COMMENT_NODE | The node is a comment. |
| DOCUMENT_NODE | The node is a document node. |
| ELEMENT_NODE | The node is an element node. |
| TEXT_NODE | The node is a text node. |

Element: The Element interface represents nodes that correspond to elements in the XML document. Element extends Node, so any object that implements Element is also a Node. Table 5-5 lists some of the most useful methods of this interface.

| Method | Description |
| :--- | :--- |
| String getAttribute(String name) | Gets the value of the specified attribute. |
| NodeList getElementsByTagName(String name) | Gets a NodeList object that contains all the element nodes that are contained within this element and have the specified name. |
| boolean hasAttribute(String name) | Determines whether the element has the specified attribute. |