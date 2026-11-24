Unlike LINQ to Datasets, which did not require the development of new ADO.NET classes, LINQ to XML did require that new XML classes be written. If you think back to our discussion of LINQ to Datasets, you will remember that our LINQ queries were performed against data tables, the same DataTable class that existed in .NET 2.0. The simple rectangular structure of a DataTable combined with its already existing implementation of IEnumerable (actually, its implementation of the even more LINQ-able IListSource interface) made it a natural for LINQ implementation.

The same cannot be said for the XmlDocument and XPathDocument classes. First, their hierarchical structure is more complex than relational, preventing them from providing a generic enumeration. And second, their specific enumerations have already been defined and not by Microsoft. These enumerations have been defined by the World Wide Web Consortium, and developers know them as axes, such as Descendant, Child, and Ancestor-or-self. Therefore, new classes that paralleled the old XML document and XPath classes and that provided LINQ syntax for making XPath selections were added to .NET.

These classes, referred to as the X classes, duplicate some capabilities that already existed in .NET 2.0, such as loading an XML document from a stream into a document object, saving an XML document from a document object to a stream, and querying/modifying the nodes of a document. What the X classes add to .NET is LINQ syntax for specifying XPath queries and very flexible constructors. That might not seem like much of an addition, but it is. To see why, consider that XDocuments and XElements can be constructed from the following:

+   - An incoming XML stream
+   - Literal values
+   - An object
+   - A collection of objects
+   - A collection of objects that each contains collections of objects
+   - The output from a LINQ to Objects query

It is a somewhat deliberately redundant list, but it all comes down to this: It is easier than it has ever been for a smart-device application to selectively gather and arrange any information that exists anywhere in that application and deliver it to a remote recipient, or to the device store as XML in any format. It is a strong claim, so we best support it with some code.