detailed discussion about the ADO.NET 3.5 Entity Framework and ADO.NET 3.5 Entity Data Model, including the Entity Data Model Wizard, Entity Data Model Designer, and Entity Model Browser with a real example project EDModel. Review that section to get more details on the implementation of LINQ to Entities. A complete example project EDModel that uses LINQ to Entities query can be found in the folder DBProjects\Chapter 5 located at the accompanying ftp site (see Chapter 1).

# 4.8 LINQ TO XML

LINQ to XML was developed with Language-Integrated Query over XML in mind and takes advantage of standard query operators and adds query extensions specific to XML. LINQ to XML is a modernized in-memory XML programming API designed to take advantage of the latest .NET Framework language innovations. It provides both DOM and XQuery/XPath like functionality in a consistent programming experience across the different LINQ-enabled data access technologies.

There are two major perspectives for thinking about and understanding LINQ to XML. From one perspective you can think of LINQ to XML as a member of the LINQ Project family of technologies with LINQ to XML providing an XML Language-Integrated Query capability along with a consistent query experience for objects, relational database (LINQ to SQL, LINQ to DataSet, LINQ to Entities), and other data access technologies as they become LINQ-enabled. From another perspective you can think of LINQ to XML as a full-feature in-memory XML programming API comparable to a modernized, redesigned Document Object Model XML programming API plus a few key features from XPath and XSLT.

LINQ to XML is designed to be a lightweight XML programming API. This is true from both a conceptual perspective, emphasizing a straightforward, easy-to-use programming model, and from a memory and performance perspective. Its public data model is aligned as much as possible with the W3C XML Information Set.

# 4.8.1 LINQ to XML Class Hierarchy

First let's have a global picture about the LINQ to XML Class Hierarchy shown in Figure 4.52. The following important points should be noted when studying this class hierarchy:

+   1. Although XElement is low in the class hierarchy, it is the fundamental class in LINQ to XML. XML trees are generally made up of a tree of XElements. XAttributes are name/value pairs associated with an XElement. XDocuments are created only if necessary, such as to hold a Document Type Definitions (DTD) or top-level XML processing instruction (XProcessingInstruction). All other XNodes can only be leaf nodes under an XElement or possibly an XDocument (if they exist at the root level).
+   
+   2. XAttribute and XNode are peers derived from a common base class XObject. XAttributes are not XNodes because XML attributes are really name value pairs associated with an XML element not nodes in the XML tree. Contrast this with W3C DOM.
+   
+   3. XText and XCData are exposed in this version of LINQ to XML, but as discussed above, it is best to think of them as a semihidden implementation detail except when exposing text