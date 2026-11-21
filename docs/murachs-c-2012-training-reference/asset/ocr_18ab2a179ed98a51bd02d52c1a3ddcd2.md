# An introduction to XML

This topic introduces you to the basics of XML. Here, you’ll learn what XML is, how it is used, and the rules you must follow to create a simple XML document.

# An XML document

XML (Extensible Markup Language) is a standard way to structure data by using tags that identify each data element. In some ways, XML is similar to HTML, the markup language that’s used to format HTML documents on the World Wide Web. As a result, if you’re familiar with HTML, you’ll have no trouble learning how to create XML documents.

Figure 22-1 shows a simple XML document that contains data for three products. Each product has a code, description, and price. In the next two figures, you’ll learn how the tags in this XML document work. But even without knowing those details, you can pick out the code, description, and price for each of the three products represented by this XML document.

XML was designed as a way to structure data that’s sent over the World Wide Web. When you use .NET to develop web applications, though, you don’t have to deal directly with XML. Instead, the .NET Framework classes handle the XML details for you.

Besides its use for web applications, XML is used internally throughout the .NET Framework to store data and to exchange data between various components of the Framework. In particular, the database features described in section 4 rely on XML. When you retrieve data from a database, for example, the .NET Framework converts the data to XML. However, since this is done automatically, the programmer doesn’t have to deal with XML directly.

You can also use XML files as an alternative to the text and binary files described in chapter 21. Later in this chapter, for example, you’ll learn how to create a ProductDB class for the Product Maintenance application that uses an XML file.