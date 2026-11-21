# Common methods of the XmlWriter class

| Method | Description |
| :--- | :--- |
| Create(path) | A static method that creates an XmlWriter object using the specified path or file name. |
| Create(path, settings) | A static method that creates an XmlWriter object using the specified path or file name and the specified XmlWriterSettings object. |
| WriteStartDocument() | Writes an XML declaration line at the beginning of a document. |
| WriteComment(comment) | Writes a comment to the XML document. |
| WriteStartElement(elementName) | Writes a start tag using the element name you provide. |
| WriteAttributeString(attributeName, value) | Adds an attribute to the current element. |
| WriteEndElement() | Writes an end tag for the current element. |
| WriteElementString(elementName, content) | Writes a complete element including a start tag, content, and end tag. |
| Close() | Closes the XmlWriter object. |

# Common properties of the XmlWriterSettings class

| Property | Description |
| :--- | :--- |
| Indent | Gets or sets a Boolean value that indicates whether to indent elements. |
| IndentChars | Gets or sets the string to use when indenting. |

# Description

+   - The XmlWriter class lets you write XML data to a file.
+   - When you create an XmlWriter object, you specify the name or path of the file where you want to write the XML. If the file already exists, it's deleted and then recreated.
+   - When you create an XmlWriter object, you can also use an XmlWriterSettings object to specify the settings that will be used by the XmlWriter object.
+   - If you attempt to create an invalid XML document, an XmlException will be thrown. For example, an XmlException will be thrown if you try to write two XML declarations or if you try to write an end tag before you've written a start tag.