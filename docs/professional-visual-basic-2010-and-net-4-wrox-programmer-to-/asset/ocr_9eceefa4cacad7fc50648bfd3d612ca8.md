![](bbox=[0.146, 0.086, 0.694, 0.303])

FIGURE 9-13

While most developers won't need to create lambda expressions, they provide powerful tools when working with XML or other code.

# SUMMARY

The beauty of XML is that it isolates data representation from data display. Technologies such as HTML contain data that is tightly bound to its display format. XML does not suffer this limitation, and at the same time it has the readability of HTML. Accordingly, the XML facilities available to a Visual Basic application are vast, and a large number of XML-related features, classes, and interfaces are exposed by the .NET Framework.

This chapter showed you how to use System.Xml.Serialization.XmlSerializer to serialize classes. Source Code Style attributes were introduced in conjunction with serialization. This style of attributes enables the customization of the XML serialized to be extended to the source code associated with a class. What is important to remember about the direction of serialization classes is that a required change in the XML format becomes a change in the underlying source code. Developers should resist the temptation to rewrite serialized classes in order to conform to some new XML data standard (such as the example movie order format endorsed by the consortium of movie rental establishments). Technologies such as XSLT, exposed via the System.Xml.Query namespace, should be examined first as alternatives. This chapter demonstrated how to use XSLT style sheets to transform XML data using the classes found in the System.Xml.Query namespace.

The most useful classes and interfaces in the System.Xml namespace were reviewed, including those that support document-style XML access: XmlDocument, XmlNode, XmlElement, and XmlAttribute. The System.Xml namespace also contains classes and interfaces that support stream-style XML access: XmlReader and XmlWriter.

Next, you looked at how to use XML with ASP.NET. While you can use the XmlReader and XmlDocument (and related) classes with ASP.NET, there are included controls to make working with XML easier.

This chapter also described how to use LINQ to XML and some of the options available to you in reading from and writing to XML files and XML sources, whether the source is static or dynamic.

You were also introduced to the new LINQ to XML helper objects XDocument, XElement, XNamespace, XAttribute, and XComment. These outstanding new objects make working with XML easier than ever before.

Finally, you looked at lambda expressions. While lambda expressions are not specifically for use with XML, you saw how they can fit into a solution that processes XML.