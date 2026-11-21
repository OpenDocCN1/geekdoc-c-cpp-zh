
## Perspective

In this chapter, you learned the basics of reading and writing XML documents using the XmlReader and XmlWriter classes. With these skills, you should be able to incorporate simple XML documents into your applications. You should also have a better appreciation for the way XML is used internally by the database applications that you learned about in section 4.

However, this chapter is only an introduction to XML that omits some important features. For example, you can use XML schemas to define the layout for an XML document. Then, you can use .NET classes to make sure an XML document conforms to its schema. You can also use DOM, which stands for Document Object Model, to treat an entire XML document as a single XmlDocument object with property collections that represent the XML document's nodes. In short, there's a lot more to learn before you master XML.

## Terms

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

## Exercise 22-1 Work with an XML file

- 1. Open the project in the C:\C# 2012\Chapter 22\CustomerXML directory. This is the CustomerMaintenance application that you developed for the chapter 12 exercises, but it doesn't save or retrieve the data.

- 2. Use Visual Studio to open the Customers.xml file that's stored in the C:\C# 2012\Files directory. This should open this file in the XML Editor so you can see how this data is structured.

- 3. In the CustomerDB class, add code to the GetCustomers and SaveCustomers methods so they read the data from the Customers.xml file into a List<> of Customer objects and write the data from a List<> of Customer objects to the XML file.

- 4. Test the application by adding and deleting customers. To verify that the data is being saved to disk, you can stop the application and run it again. You can use Visual Studio to view the XML file in the XML Editor. Or you can double-click on the file in Windows Explorer. On most systems, this displays the XML file in your default web browser.

## How to use LINQ

In this chapter, you'll learn the basic skills for using a feature of C# called LINQ. LINQ provides a way for you to query a data source using constructs that are built into the C# language. That way, you can use the same language to access a variety of data sources.

In this chapter, I'll focus on using LINQ with in-memory data structures such as arrays and generic lists. Keep in mind as you read this chapter, though, that you can also use the same skills to query datasets, relational databases, and XML files.

To give you an idea of how that works, I'll present two applications at the end of this chapter that perform the same function. The first one will use LINQ to query two generic lists, and the second one will use LINQ to query two tables in a typed dataset. Once you see how similar the queries for these applications are, you should begin to understand the real power of using LINQ.

- Basic concepts for working with LINQ ............ 708
- How LINQ is implemented ............ 708
- Advantages of using LINQ ............ 708
- The three stages of a query operation ............ 710
- How to code a LINQ query ............ 712
- How to identify the data source for a query ............ 712
- How to filter the results of a query ............ 714
- How to sort the results of a query ............ 716
- How to select fields from a query ............ 718
- How to join data from two or more data sources ............ 720
- A Customer Invoice application that uses generic lists ............ 722
- The user interface ............ 722
- The code for the form ............ 724
- A Customer Invoice application that uses a typed dataset ............ 726
- The dataset schema ............ 726
- The code for the form ............ 728
- Perspective ............ 730

## Basic concepts for working with LINQ

As its name implies, LINQ, or Language-Integrated Query, lets you query a data source using the C# language. Before you learn how to code LINQ queries, you need to learn some concepts related to LINQ, such as how LINQ is implemented and what the three stages of a query operation are. In addition, you'll want to know the advantages you'll get from using LINQ so you can decide for yourself if it's a feature you want to use.

## How LINQ is implemented

LINQ is implemented as a set of methods that are defined by the Enumerable class. Because these methods can only be used in a query operation, they're referred to as query operators. To make it easy to use the query operators, C# provides keywords that give you access to the operators. The keywords you're most likely to use are listed at the top of figure 23-1.

If you've ever coded a query using SQL, you shouldn't have any trouble understanding what each of these keywords does. For example, you use the from keyword to identify the data source for the query. You use the where keyword to filter the data that's returned by the query. And you use the select keyword to identify the fields you want to be returned by the query. You'll learn how to code queries that use all of these keywords later in this chapter.

## Advantages of using LINQ

Figure 23-1 also lists several advantages of LINQ. Probably the biggest advantage is that it lets you query different types of data sources using the same language. As you'll see in this chapter, for example, you can use the same language to query an array and a generic list of objects. Keep in mind as you read this chapter, though, that you can use these same skills to query more sophisticated data sources such as datasets and databases.

The key to making this work is that the query language is integrated into C#. Because of that, you don't have to learn a different query language for each type of data source you want to query. In addition, as you enter your queries, you can take advantage of the IntelliSense features that are provided for the C# language. The compiler can catch errors in the query, such as a field that doesn't exist in the data source, so you don't get errors at runtime. And when a runtime error does occur, you can use the Visual Studio debugging features to determine its cause.

Finally, if you're working with a relational data source such as a SQL Server database, you can use designer tools provided by Visual Studio to develop an object-relational mapping. Then, you can use LINQ to query the objects defined by this mapping, and the query will be converted to the form required by the data source. This can make it significantly easier to work with relational data sources.

## Some of the C# keywords for working with LINQ

| Keyword | Description |
| --- | --- |
| from | Identifies the source of data for the query. |
| where | Provides a condition that specifies which elements are retrieved from the data source. |
| orderby | Indicates how the elements that are returned by the query are sorted. |
| select | Specifies the content of the returned elements. |
| join | Combines data from two data sources. |

## Advantages of using LINQ

- Makes it easier for you to query a data source by integrating the query language with C#.
- Makes it easier to develop applications that query a data source by providing IntelliSense, compile-time syntax checking, and debugging support.
- Makes it easier for you to query different types of data sources because you use the same basic syntax for each type.
- Makes it easier for you to use objects to work with relational data sources by providing designer tools that create object-relational mappings.

## Description

- Language-Integrated Query (LINQ) provides a set of query operators that are available as keywords from the C# language. You use these keywords to define a query expression that identifies the data you want to retrieve from the data source.
- To use LINQ with a data source, the data source must implement the IEnumerable<T> interface or another interface that implements IEnumerable<T> such as IQueryable<T>. For more information on interfaces, see chapter 15.
- A data source such as an array or an array list that supports the non-generic IEnumerable interface can also be used with LINQ.

## Note

- The LINQ operators are implemented as methods of the Enumerable class. Although you can execute these methods directly, you're more likely to use the keywords that are built into the C# language.
