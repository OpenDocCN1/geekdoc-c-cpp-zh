# 7.3 LINQ to XML

Since the earliest planning stages of .NET, Microsoft has been authoring classes to provide XML support for developers, introducing new classes, and refining old ones to keep pace with the ever-evolving World Wide Web Consortium specifications. With the release of .NET 2.0, developers were presented with an enormous amount of XML support, as Table 7.3 illustrates. This raises the obvious question: Why add even more XML support?

The answer is this: Microsoft is committed to providing LINQ support for collections of objects, including collections of XML objects; that is, support for XML documents. And since an XML document is a collection of XML objects—attributes, elements, directives, comments, and so on—LINQ to XML became a highly desirable feature, and highly desirable features make it into the released product.

# TABLE 7.3: XML Support in .NET 2.0

| Feature | Classes | Comments |
| :--- | :--- | :--- |
| Readers and writers | XmlReader, XmlWriter | Reads/writes XML to and from a stream one node at a time. Tedious to program for. Used by other classes to retrieve and store XML |
| Schema validation | XmlReader | Warns of, or rejects, incoming XML that does not comply with the specified schema |
| Document objects | XmlDocument or XPathDocument, plus various node classes and other supporting classes | Holds an entire XML document or fragment in memory. Provides XPath querying of the document. May provide for modification of document contents |
| XSLT transformations | XslTransform | Provides for the transformation of an XML document into XML of a different format or into HTML or into any text format |
| XML serialization | Generic classes | Provides for object content to be serialized/deserialized to and from a stream |