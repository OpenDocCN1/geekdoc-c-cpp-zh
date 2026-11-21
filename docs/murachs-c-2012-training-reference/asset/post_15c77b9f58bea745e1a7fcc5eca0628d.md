
## Code that writes an XML document

```
// create the path variable
string path = @"C:\C# 2012\Files\Products.xml";

// create the XmlWriterSettings object
XmlWriterSettings settings = new XmlWriterSettings();
settings.Indent = true;
settings.IndentChars = "  ";

// create the XmlWriter object
XmlWriter xmlOut = XmlWriter.Create(path, settings);

// write the start of the document
xmlOut.WriteStartDocument();
xmlOut.WriteStartElement("Products");

// write each Product object to the xml file
foreach (Product product in products)
{
    xmlOut.WriteStartElement("Product");
    xmlOut.WriteAttributeString("Code",
        product.Code);
    xmlOut.WriteElementString("Description",
        product.Description);
    xmlOut.WriteElementString("Price",
        Convert.ToString(product.Price));
    xmlOut.WriteEndElement();
}

// write the end tag for the root element
xmlOut.WriteEndElement();

// close the XmlWriter object
xmlOut.Close();
```

## Description

- This example saves a List<> collection of Product objects as an XML document. The resulting XML document will be like the one in figure 22-1.
- To set the path for an XML file in the current project, you can use two dots to refer to the parent directory as in: @"...\Products.xml"
- This works because the current project is run from the bin\Debug subdirectory of the project directory.

## How to use the XmlReader class

To read an XML document, you can use the XmlReader class that's summarized in figure 22-7. Like the XmlWriter class, the XmlReader class is an abstract class. As a result, to create an object from this class, you must use the static Create method that's available from the class. When you do that, you must supply the path of the XML file as a string. In addition, you can optionally supply an XmlReaderSettings object that contains any settings that you want to set for the XmlReader object.

For example, you typically want to set the IgnoreWhitespace property of the XmlReaderSettings object to indicate how you want to handle white space. White space refers to spaces, tabs, and return characters that affect the appearance but not the meaning of an XML document. To simplify the task of processing XML data, you typically set the IgnoreWhitespace property to true. That way, the XmlReader object will automatically skip white space in the XML document, and you won't have to write code to handle it.

Similarly, you typically want to set the IgnoreComments property of the XmlReaderSettings object to true. That way, the XmlReader object will automatically skip any comments in the XML document, and you won't have to write code to handle them.

To read data from an XML document, you can use the various Read methods of the XmlReader class. This class treats an XML document as a series of nodes, and you can use the basic Read method to read the next node from the file. Because the concept of nodes is so important to reading XML data, the next figure describes them in detail and walks you through the process of reading a simple XML document node by node. For now, you just need to know that every tag in an XML document is treated as a separate node, and each element's content is also treated as a separate node. Attributes, however, are not treated as nodes. Instead, an attribute is treated as part of a start tag node.

When you invoke the Read method, the XmlReader gets the next node from the XML document and makes that node the current node. Then, you can use the XmlReader's NodeType, Name, or Value property to retrieve the node's type, name, or value. If you read past the last node in the document, the EOF property is set to true. As a result, you can use this property to tell when you have reached the end of the file.

In fact, you can process an entire XML document by using just the Read method to read the document's nodes one at a time, by using the NodeType property to determine what type of node has just been read, and by taking appropriate action based on the node type.

However, the XmlReader has several other methods that simplify the task of parsing an XML document. For example, you can use the ReadToDescendant and ReadToNextSibling methods to read up to the element that you want to process. In addition, you can use the ReadElementContentAsString and ReadElementContentAsDecimal methods to read content from an element that contains content.

## Common members of the XmlReader class

| Indexer | Description |
|---|---|
| [name] | Gets the value of the specified attribute. If the current element doesn't have the attribute, an empty string is returned. |
| Property | Description |
| NodeType | Returns a member of the XmlNodeType enumeration that indicates the type of the current node. |
| Name | Gets the name of the current node, if the node has a name. |
| Value | Gets the value of the current node, if the node has a value. |
| EOF | Returns a true value if the reader has reached the end of the stream. |
| Method | Description |
| Create(path) | A static method that creates an XmlReader object using the specified path or file name. |
| Create(path, settings) | A static method that creates an XmlReader object using the specified path or file name and the specified XmlReaderSettings object. |
| Read() | Reads the next node. |
| ReadStartElement(name) | Checks that the current node is a start tag with the specified name, then advances to the next node. |
| ReadEndElement() | Checks that the current node is an end tag, then advances to the next node. |
| ReadToDescendant(name) | If the specified descendant element is found, this method advances to it and returns a true value. Otherwise, it advances to the end tag of the current element and returns a false value. |
| ReadToNextSibling(name) | If the specified sibling element is found, this method advances to it and returns a true value. Otherwise, it advances to the end tag of the current element and returns a false value. |
| ReadElementContentAsString() | Reads the current element, returns the content as a string, and moves past the element's end tag. |
| ReadElementContentAsDecimal() | Reads the current element, returns the content as a decimal value, and moves past the element's end tag. |
| Close() | Closes the XmlWriter and releases any resources. |

## Common properties of the XmlReaderSettings class

| Property | Description |
|---|---|
| IgnoreWhitespace | Gets or sets a Boolean value that indicates whether to ignore white space. If set to false, white space is treated as a node. |
| IgnoreComments | Gets or sets a Boolean value indicating whether to ignore comments. |

## Description

- Some of these methods throw an XmlException if they encounter an unexpected situation such as when the next element does not match the specified name.

The ReadStartElement method starts by confirming that the current node is a start tag. If it is, the method checks to make sure that the name of the start tag matches the name you supply as an argument. If both of these conditions are met, the method then reads the next node. Otherwise, an XmlException is thrown.

The ReadEndElement method is similar, but it checks to make sure the current node is an end tag rather than a start tag, and it doesn't check the element name. If the current node is an end tag, the ReadEndElement method reads the next node. Otherwise, it throws an XmlException.

The ReadElementContentAsString method reads a simple content element (an element that has content but no child elements) and returns its content node as a string. However, if the element contains child elements rather than simple content, an XmlException is thrown. After the element is read, the reader moves past the end element tag so it's positioned to read the next element.

The ReadElementContentAsDecimal method works similarly. However, this method also converts the content that's stored in the element from a string to a decimal value and returns that value. If this method isn't able to convert the content to a decimal value, it throws an XmlException.

To read attributes, you can use the indexer of the XmlReader object. To do that, you code the name of the attribute as a string argument within brackets. Of course, this only works if the current node has an attribute with the specified name.

## How the XmlReader class reads nodes

To use the XmlReader class properly, you need to understand exactly how it reads nodes. To help you with that, figure 22-8 presents a simple XML document and lists all of the nodes contained in that document. Even though this document contains just one Product element with two child elements, there are 12 nodes.

By studying this figure, you can see how the methods of the XmlReader class read the nodes. The first node is the XML declaration. The second node is the comment. The third node is the start tag for the Products element. And so on.

Notice that when the start tag for the Product element is reached, the Code attribute is available via the indexer. Also notice that the Description and Price child elements each use three nodes: one for the start tag, one for the content, and one for the end tag.
