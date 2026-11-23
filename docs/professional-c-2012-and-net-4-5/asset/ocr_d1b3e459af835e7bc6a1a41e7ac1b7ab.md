# # USING THE DOM IN .NET

The DOM implementation in .NET supports the W3C DOM Level 1 and Core DOM Level 2 specifications. The DOM is implemented through the XmlNode class, which is an abstract class that represents a node of an XML document.

There is also an XmlNodeList class, which is an ordered list of nodes. This is a live list of nodes, and any changes to any node are immediately reflected in the list. XmlNodeList supports indexed access or iterative access.

The XmlNode and XmlNodeList classes make up the core of the DOM implementation in the .NET Framework. The following table lists some of the classes that are based on XmlNode.

| CLASS NAME | DESCRIPTION |
| :--- | :--- |
| XmlLinkedNode | Returns the node immediately before or after the current node. Adds NextSibling and PreviousSibling properties to XmlNode. |
| XmlDocument | Represents the entire document. Implements the DOM Level 1 and Level 2 specifications. |
| XmlDocumentFragment | Represents a fragment of the document tree |
| XmlAttribute | Represents an attribute object of an XmlElement object |
| XmlEntity | Represents a parsed or unparsed entity node |
| XmlNotation | Contains a notation declared in a DTD or schema |

The following table lists classes that extend XmlCharacterData.

| CLASS NAME | DESCRIPTION |
| :--- | :--- |
| XmlCDataSection | Represents a CDATA section of a document |
| XmlComment | Represents an XML comment object |
| XmlSignificantWhitespace | Represents a node with whitespace. Nodes are created only if the PreserveWhiteSpace flag is true. |
| XmlWhitespace | Represents whitespace in element content. Nodes are created only if the PreserveWhiteSpace flag is true. |
| XmlText | Represents the textual content of an element or attribute |

The following table lists classes that extend the XmlLinkedNode.

| CLASS NAME | DESCRIPTION |
| :--- | :--- |
| XmlDeclaration | Represents the declaration node (e.g., <?xml version='1.0' ?>) |
| XmlDocumentType | Represents data relating to the document type declaration |
| XmlElement | Represents an XML element object |
| XmlEntityReferenceNode | Represents an entity reference node |
| XmlProcessingInstruction | Contains an XML processing instruction |

As you can see, .NET makes available a class to fit about any XML type that you might encounter, which means you end up with a very flexible and powerful tool set. This section can't look at every class in detail, but you will see several examples to give you an idea of what you can accomplish.