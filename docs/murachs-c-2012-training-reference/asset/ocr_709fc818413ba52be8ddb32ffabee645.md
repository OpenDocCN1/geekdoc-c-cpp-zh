The ReadStartElement method starts by confirming that the current node is a start tag. If it is, the method checks to make sure that the name of the start tag matches the name you supply as an argument. If both of these conditions are met, the method then reads the next node. Otherwise, an XmlException is thrown.

The ReadEndElement method is similar, but it checks to make sure the current node is an end tag rather than a start tag, and it doesn't check the element name. If the current node is an end tag, the ReadEndElement method reads the next node. Otherwise, it throws an XmlException.

The ReadElementContentAsString method reads a simple content element (an element that has content but no child elements) and returns its content node as a string. However, if the element contains child elements rather than simple content, an XmlException is thrown. After the element is read, the reader moves past the end element tag so it's positioned to read the next element.

The ReadElementContentAsDecimal method works similarly. However, this method also converts the content that's stored in the element from a string to a decimal value and returns that value. If this method isn't able to convert the content to a decimal value, it throws an XmlException.

To read attributes, you can use the indexer of the XmlReader object. To do that, you code the name of the attribute as a string argument within brackets. Of course, this only works if the current node has an attribute with the specified name.

# How the XmlReader class reads nodes

To use the XmlReader class properly, you need to understand exactly how it reads nodes. To help you with that, figure 22-8 presents a simple XML document and lists all of the nodes contained in that document. Even though this document contains just one Product element with two child elements, there are 12 nodes.

By studying this figure, you can see how the methods of the XmlReader class read the nodes. The first node is the XML declaration. The second node is the comment. The third node is the start tag for the Products element. And so on.

Notice that when the start tag for the Product element is reached, the Code attribute is available via the indexer. Also notice that the Description and Price child elements each use three nodes: one for the start tag, one for the content, and one for the end tag.