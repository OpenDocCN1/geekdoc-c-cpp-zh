
## Common members of the XmlReader class

| Indexer | Description |
|---|---|
| [name] | Gets the value of the specified attribute. If the current element does not have the attribute, an empty string is returned. |

| Property | Description |
|---|---|
| NodeType | Returns a member of the XmlNodeType enumeration that indicates the type of the current node. |
| Name | Gets the name of the current node, if the node has a name. |
| Value | Gets the value of the current node, if the node has a value. |
| EOF | Returns a true value if the reader has reached the end of the stream. |

| Method | Description |
|---|---|
| Create(path) | A static method that creates an XmlReader object using the specified path or file name. |
| Create(path, settings) | A static method that creates an XmlReader object using the specified path or file name and the specified XmlReaderSettings object. |
| Read() | Reads the next node. |
| ReadStartElement(name) | Checks that the current node is a start tag with the specified name, then advances to the next node. |
| ReadEndElement() | Checks that the current node is an end tag, then advances to the next node. |
| ReadToDescendant(name) | If the specified descendant element is found, this method advances to it and returns a true value. Otherwise, it advances to the end tag of the current element and returns a false value. |
| ReadToNextSibling(name) | If the specified sibling element is found, this method advances to it and returns a true value. Otherwise, it advances to the end tag of the current element and returns a false value. |
| ReadElementContentAsString() | Reads the current element, returns the content as a string, and moves past the element’s end tag. |
| ReadElementContentAsDouble() | Reads the current element, returns the content as a double value, and moves past the element’s end tag. |
| Close() | Closes the XmlReader and releases any resources. |

## Common properties of the XmlReaderSettings class

| Property | Description |
|---|---|
| IgnoreWhitespace | Gets or sets a Boolean value that indicates whether to ignore white space. If set to false, white space is treated as a node. |
| IgnoreComments | Gets or sets a Boolean value indicating whether to ignore comments. |

### Description

- Some of these methods throw an XmlException if they encounter an unexpected situation, such as when the next element does not match the specified name.

The ReadStartElement method starts by confirming that the current node is a start tag. If it is, the method checks to make sure that the name of the start tag matches the name you supply as an argument. If both of these conditions are not met, the method then reads the next element. Otherwise, an XmlException is thrown.

The ReadEndElement method is similar, but it checks to make sure that the current node is an end tag rather than a start tag, and it doesn't check the element name. If the current node is an end tag, the ReadEndElement method reads the next node. Otherwise, it throws an XmlException.

The ReadElementContentAsString method reads a simple content element (an element that has content but no child elements) and returns its content node as a string. However, if the element contains child elements rather than simple content, an XmlException is thrown. After the element is read, the reader moves past the end element so it's positioned to read the next element.

The ReadElementContentAsDouble method works similarly. However, this method also converts the content that's stored in the element from a string to a double value and returns that value. If this method isn't able to convert the content to a double value, it throws an XmlException.

To read attributes, you can use the indexer of the XmlReader object. To do that, you code the name of the attribute as a string argument within brackets. Of course, this only works if the current node has an attribute with the specified name.

## How the XmlReader class reads nodes

To use the XmlReader class properly, you need to understand exactly how it reads nodes. To help you with that, figure 18-8 presents a simple XML document and lists all of the nodes contained in that document. Even though this document contains just one Product element with two child elements, there are 12 nodes.

By studying this figure, you can see how the methods of the XmlReader class read the nodes. The first node is the XML declaration tag. The second node is the comment. The third node is the start tag for the Products element. And so on.

Notice that when the start tag for the Product element is reached, the Code attribute is available via the indexer. Also notice that the Description and Price child elements each use three nodes: one for the start tag, one for the content, and one for the end tag.

## An XML document

```
<?xml version="1.0" encoding="utf-8" ?>
<!-- Product data -->
<Products>
    <Product Code="CS08">
        <Description>Murach's C# 2008</Description>
        <Price>54.50</Price>
    </Product>
</Products>
```

## The XML nodes in this document

| NodeType | Name | Other properties |
|---|---|---|
| XmlDeclaration | xml | |
| Comment | | Value = "Product data" |
| Element | Products | |
| Element | Product | ["Code"] = "CS08" |
| Element | Description | |
| Text | | Value = "Murach's C# 2008" |
| EndElement | Description | |
| Element | Price | |
| Text | | Value = "54.50" |
| EndElement | Price | |
| EndElement | Product | |
| EndElement | Products | |

### Description

- The XmlReader class lets you read the contents of an XML document one node at a time.
- For the XML declaration and each comment, the XmlReader class parses one node.
- For each element without content (usually, a parent element), the XmlReader class parses two nodes: an Element node for the start tag and an EndElement node for the end tag.
- For each element with content, the XmlReader class parses three nodes: an Element node for the element's start tag, a Text node for the element's text value, and an EndElement node for the element's end tag.
- If an element contains an attribute, the attribute is available via the indexer when the Element node is read.

### Notes

- This example assumes that the IgnoreWhitespace property of the XmlReaderSettings object has been set to true, so white space is ignored.
- The NodeType, Name, Value, and indexer values shown in the table above correspond to the NodeType, Name, and Value properties and the indexer of the XmlReader class.

## Code that reads an XML document

Figure 18-9 shows code that loads the contents of the Products.xml file into a List<> collection of Product objects. The first statement creates a new List<> collection to store the Product objects. The second statement specifies the path for the Products.xml file, which is in the C:\C++ 2008 Files directory. The next three statements create an XmlReaderSettings object and set its IgnoreWhitespace and IgnoreComments properties so the reader will ignore any nodes for whitespace or comments. Then, this code creates an XmlReader object by passing the specified path and settings to the static Create method of the XmlReader class.

After the XmlReader object has been created, the ReadToDescendant method is used to read past any nodes in the XML file that occur before the first Product element. If this method returns a true value, it indicates that a Product element was found. Then, a do-while loop reads and processes the data for each Product element in the file. This loop begins by using the indexer to retrieve the value of the Code attribute. This works because the do-while loop always begins with the reader positioned at the start tag for the Product element.

After the Code attribute has been retrieved and stored in the Product object, the loop uses the ReadStartElement method to advance to the next node, which is the Description element’s start tag. Although it’s also possible to use a Read method here, the ReadStartElement ensures that the reader is on the Product element.

After the reader has been positioned at the Description element, the next two statements use the ReadElementContentAsString and ReadElementContentAsDouble methods to retrieve the contents of the Description and Price elements. Then, the last line adds the Product object to the List<> collection.

Note that the ReadToNextSibling method is coded as the condition at the end of the do-while loop. As a result, if the XML document contains another Product element, this method advances to the start tag for the next Product element and returns a true value so the loop will repeat. However, if the XML document doesn’t contain another Product element, this method will return a false value and the loop won’t repeat. In that case, the Close method is called to close the reader.

If the Products.xml file doesn’t contain an XML document like the one that’s expected, one of the Read methods will throw an exception of the XmlException type. To catch this type of exception, you can code a try-catch statement just as you would for any other type of exception.

## A class that works with an XML file

Figure 18-10 presents the code for a ProductDB class that works with the data in an XML file. This shows how the code presented in this chapter can be used to implement the database class that’s used by the Product Maintenance application that was presented in chapter 12. If you understood the earlier version of this application, you shouldn’t have any trouble understanding how
