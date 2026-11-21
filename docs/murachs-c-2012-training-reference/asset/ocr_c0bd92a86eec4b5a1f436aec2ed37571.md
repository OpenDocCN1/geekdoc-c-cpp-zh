# Perspective

In this chapter, you learned the basics of reading and writing XML documents using the XmlReader and XmlWriter classes. With these skills, you should be able to incorporate simple XML documents into your applications. You should also have a better appreciation for the way XML is used internally by the database applications that you learned about in section 4.

However, this chapter is only an introduction to XML that omits some important features. For example, you can use XML schemas to define the layout for an XML document. Then, you can use .NET classes to make sure an XML document conforms to its schema. You can also use DOM, which stands for Document Object Model, to treat an entire XML document as a single XmlDocument object with property collections that represent the XML document's nodes. In short, there's a lot more to learn before you master XML.

# Terms

| Term | Definition |
| --- | --- |
| XML (Extensible Markup Language) | child element |
| tag | parent element |
| XML document | root element |
| XML declaration | attribute |
| element | white space |
| start tag | node |
| end tag | current node |
| content | |

# Exercise 22-1 Work with an XML file

+   1. Open the project in the C:\C# 2012\Chapter 22\CustomerXML directory. This is the CustomerMaintenance application that you developed for the chapter 12 exercises, but it doesn't save or retrieve the data.

+   2. Use Visual Studio to open the Customers.xml file that's stored in the C:\C# 2012\Files directory. This should open this file in the XML Editor so you can see how this data is structured.

+   3. In the CustomerDB class, add code to the GetCustomers and SaveCustomers methods so they read the data from the Customers.xml file into a List<> of Customer objects and write the data from a List<> of Customer objects to the XML file.

+   4. Test the application by adding and deleting customers. To verify that the data is being saved to disk, you can stop the application and run it again. You can use Visual Studio to view the XML file in the XML Editor. Or you can double-click on the file in Windows Explorer. On most systems, this displays the XML file in your default web browser.