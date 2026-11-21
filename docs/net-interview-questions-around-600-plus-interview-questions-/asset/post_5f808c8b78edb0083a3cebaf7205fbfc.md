
## 13 XML

> Note : In this chapter we will first just skim through basic XML interview questions so that you do not get stuck up with simple questions.

### (B) What is XML?

XML (Extensible markup language) is all about describing data. Below is an XML which describes invoice data.

```
<?xml version="1.0" encoding="ISO-8859-1"?>
<invoice>
<productname>Shoes</productname>
<qty>12</qty>
<totalcost>100</totalcost>
<discount>10</discount>
</invoice>
```

An XML tag is not something predefined but it is something you have to define according to your needs. For instance in the above example of invoice all tags are defined according to business needs. The XML document is self-explanatory; anyone can easily understand looking at the XML data what exactly it means.

### (I) What is the version information in XML?

"version" tag shows which version of XML is used.

### (B) What is ROOT element in XML?

In our XML sample given previously <invoice></invoice> tag is the root element. Root element is the topmost element for an XML.

### (B) If XML does not have closing tag will it work?

No, every tag in XML which is opened should have a closing tag. For instance, if I remove </discount> tag, that XML will not be understood by a lot of applications.

### (B) Is XML case sensitive?

Yes, they are case sensitive.

### (B) What is the difference between XML and HTML?

XML describes data while HTML describes how the data should be displayed. So HTML is about displaying information while XML is about describing information.

### (B) Is XML meant to replace HTML?

No, they both go together: one is for describing data while the other is for displaying data.

### (A) Can you explain why your project needed XML?

> Note : This is an interview question where the interviewer wants to know why you have chosen XML.

Remember XML was meant to exchange data between two entities as you can define your user-friendly tags with ease. In real-world scenarios, XML is meant to exchange data. For instance, you have two applications that want to exchange information. But because they work in two completely opposite technologies, it is difficult to do it technically. For instance, one application is made in JAVA and the other in .NET. But both languages understand XML, so one of the applications will spit out an XML file which will be consumed and parsed by other applications. You can give a scenario of two applications which are working separately and how you chose XML as the data transport medium.

### (B) What is DTD (Document Type definition)?

It defines how your XML should be structured. For instance, in the above XML we want to make it compulsory to provide "qty" and "totalcost", and that these two elements can only contain numeric values. So you can define the DTD document and use that DTD document within that XML.

### (B) What is well-formed XML?

If an XML document conforms to XML rules (all tags started are closed, there is a root element, etc.), then it is a well-formed XML.

### (B) What is a valid XML?

If XML conforms to DTD rules, then it is a valid XML.

### (B) What is CDATA section in XML?

All data is normally parsed in XML, but if you want to exclude some elements, you will need to put those elements in CDATA.

### (B) What is CSS?

With CSS, you can format an XML document.

### (B) What is XSL?

XSL (the eXtensible Stylesheet Language) is used to transform an XML document into some other document. It is a transformation document that can convert XML into some other document. For instance, you can apply XSL to XML and convert it to an HTML document or probably CSV files.

### (B) What are elements and attributes in XML?

In the example below, invoice is the element and invnumber is the attribute.

```
<invoice invnumber="1002"></invoice>
```

### (B) Which are the namespaces in .NET used for XML?

"System.Xml.dll" is the actual physical file that contains all XML implementations. Below are the commonly used namespaces:

- System.Xml
- System.Xml.Schema
- System.Xml.XPath
- System.Xml.Xsl

### (A) What are the standard ways of parsing an XML document?

Twist: What is an XML parser?

An XML parser sits between the XML document and the application that wants to use the XML document. The parser exposes a set of well-defined interfaces that can be used by the application for adding, modifying, and deleting the XML document contents. Now, whatever interfaces the XML parser exposes should be standard; otherwise, that would lead to different vendors preparing their own custom ways of interacting with XML documents.

There are two standard specifications that are very common and should be followed by an XML parser:

### DOM: Document Object Model

DOM is a W3C-recommended way of treating XML documents. In DOM, we load the entire XML document into memory, which allows us to manipulate the structure and data of the XML document.

### SAX: Simple API for XML

SAX is an event-driven way of processing XML documents. In DOM, we load the whole XML document into memory, and then the application manipulates the XML document. But this is not always the best way to process large XML documents that have huge data elements. For instance, you might only want one element from the entire XML document, or you might only want to check whether the XML is proper; loading the whole XML into memory can be quite resource-intensive. SAX parsers parse the XML document sequentially and emit events such as the start and end of the document, elements, text content, etc. Applications interested in processing these events can register implementations of callback interfaces. The SAX parser then sends only those event messages that the application has requested.

![](img/2f7f6d57daf7bad0a388e880ce82d059_273_0.png)

Figure 13.1: DOM Parser loading XML document

Above is a pictorial representation of how a DOM parser works. The application queries the DOM Parser for the "quantity" field. The DOM parser loads the complete XML file into memory.

![](img/2f7f6d57daf7bad0a388e880ce82d059_273_1.png)

Figure 13.2: Returning the Quantity value back to the application

DOM parser then picks up the "quantity" tag from the memory-loaded XML file and returns it to the application.

![](img/2f7f6d57daf7bad0a388e880ce82d059_274_0.png)

As the application is interested only in the Quantity value, only the Quantity tag event is passed. All other events are suppressed.

Figure 13.3: SAX parser in action

SAX parser does not load the whole DOM into memory but uses an event-based approach. While parsing the XML file, the SAX parser emits events. For example, in the figure above, it has emitted the Invoice tag start event, Amount tag event, Quantity tag event, and Invoice end tag event. But our application is only interested in the quantity value. So the application must register with the SAX parser, indicating that it is interested only in the quantity field and not in any other field or element of the XML document. Depending on the application's interests, the SAX parser sends only those events to the application; the rest of the events are suppressed. For instance, in the figure above, only the quantity tag event is sent to the application software, and the rest of the events are suppressed.

### (A) In what scenarios will you use a DOM parser and a SAX parser?

If you do not need all the data from the XML file, the SAX approach is much preferred over DOM, as DOM can be quite memory-intensive. In short, if you need a large portion of the XML document, it is better to use DOM.

- With a SAX parser, you have to write more code than with DOM.
- If you want to write the XML to a file, DOM is the efficient way to do it.
- Sometimes, you only need to validate the XML structure and do not want to retrieve any data; for those instances, SAX is the right approach.

### (A) How was XML handled during COM times?

During COM, it was done using MSXML 4.0. Older languages like VB6 and VC++ used MSXML 4.0, which was shipped with SP1 (Service Pack 1).

> Note : This book will not show any samples for MSXML 4.0. If anyone is interested, please refer to the same in MSDN and try to compile some sample programs.

### (A) What is the main difference between MSXML and .NET Framework XML classes?

MSXML supports XMLDOM and SAX parsers, while .NET Framework XML classes support XML DOM and XML readers and writers.

MSXML supports asynchronous loading and validation while parsing. For instance, you can send synchronous and asynchronous calls to a remote URL. However, there is no direct support for synchronous and asynchronous calls in .NET Framework XML. The same can be achieved by using the "System.Net" namespaces.

### (B) What are the core functionalities in the XML .NET Framework? Can you explain them in detail?

The XML API for the .NET Framework comprises the following set of functionalities:

### XML readers

With XML readers, the client application gets a reference to an instance of a reader class. The reader class allows you to scroll forward through the contents, such as moving from node to node or element to element. You can compare it with the "SqlDataReader" object in ADO.NET, which is forward-only. In short, an XML reader allows you to browse through an XML document.

### XML writers

Using XML writers, you can store XML contents to any other storage medium. For instance, you might want to store the entire in-memory XML to a physical file or any other medium.

### XML document classes

XML documents provide an in-memory representation for the data in an XMLDOM structure as defined by W3C. They also support browsing and editing of the document. Thus, they give you a complete in-memory tree-structure representation of your XML document.
