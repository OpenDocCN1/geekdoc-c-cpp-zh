# Code that writes an XML document

Figure 22-6 shows the code that creates an XML document like the one that's in figure 22-1. This code gets its data from a List<> collection of Product objects where each product has three properties: Code, Description, and Price.

To start, this code defines a string variable that points to the Products.xml file that's stored in the C:\C# 2012\Files directory. Then, it creates an XmlWriterSettings object and sets the Indent and IndentChars properties so the XmlWriter uses four spaces to indent each level of child elements. Finally, this code creates an XmlWriter object by passing the path and settings variables to the static Create method of the XmlWriter class.

After this code creates the XmlWriter object, it uses the WriteStartDocument method to write the XML declaration for the document. In addition, it uses the WriteStartElement method to write the start tag for the root element of the document, which is the Products element.

The heart of this code is the foreach loop that writes a Product element for each Product object in the List<> collection. To write a Product element, the loop uses the WriteStartElement method to write the start tag for the Product element, and then uses the WriteAttributeString method to add the Code attribute. Next, two WriteElementString methods are used to write the Description and Price elements. Finally, the WriteEndElement method is used to write the end tag for the Product element.

Since the foreach loop is preceded by a WriteStartElement method that writes the start tag for the document's root element, the foreach loop must be followed by a WriteEndElement method that writes the end tag for the root element. After that, the Close method is used to close the XmlWriter object.

In this code, the path of the XML document is coded as an absolute path like this:

```
string path = @"C:\C# 2012\Files\Products.xml";
```

In this case, the XML file is stored in a directory other than the one where the rest of the files for the ProductMaintenance project are stored. However, if you want to use an XML file that's part of the project, you can specify a relative path like this:

```
string path = @"..\..\Products.xml";
```

This works because the exe file for the application runs from the bin\Debug subdirectory of the project directory. As a result, you need to navigate back two directory levels to get to the directory that stores the files for the project.