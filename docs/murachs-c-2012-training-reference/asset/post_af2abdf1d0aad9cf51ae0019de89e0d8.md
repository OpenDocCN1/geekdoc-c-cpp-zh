
### A class that works with a binary file

```
using System;
using System.IO;
using System.Collections.Generic;

namespace ProductMaintenance
{
    public class ProductDB
    {
        private const string dir = @"C:\\C# 2012\\Files\";
        private const string path = dir + "Products.dat";

        public static List<Product> GetProducts()
        {
            if (!Directory.Exists(dir))
                Directory.CreateDirectory(dir);

            BinaryReader binaryIn =
                new BinaryReader(
                new FileStream(path, FileMode.OpenOrCreate, FileAccess.Read));

            List<Product> products = new List<Product>();
            while (binaryIn.PeekChar() != -1)
            {
                Product product = new Product();
                product.Code = binaryIn.ReadString();
                product.Description = binaryIn.ReadString();
                product.Price = binaryIn.ReadDecimal();
                products.Add(product);
            }

            binaryIn.Close();

            return products;
        }

        public static void SaveProducts(List<Product> products)
        {
            BinaryWriter binaryOut =
                new BinaryWriter(
                new FileStream(path, FileMode.Create, FileAccess.Write));

            foreach (Product product in products)
            {
                binaryOut.Write(product.Code);
                binaryOut.Write(product.Description);
                binaryOut.Write(product.Price);
            }

            binaryOut.Close();
        }
    }
}
```

## Perspective

In this chapter, you learned how to read and write the data in text and binary files. These files can be used when you need a relatively easy way to store a limited number of records with a limited number of fields. However, when the data requirements for an application are more complex, it usually makes sense to use a database instead of text or binary files.

## Terms

| input file | binary file |
| --- | --- |
| output file | stream |
| I/O operations | output stream |
| file I/O | input stream |
| text file | text stream |
| field | binary stream |
| record | |

## Exercise 21-1 Work with a text file

- 1. Open the project in the C:\C# 2012\Chapter 21\CustomerText directory. This is the Customer Maintenance application that you developed for Exercise 12-1, but it doesn’t save or retrieve the data.
- 2. In the CustomerDB class, add code to the GetCustomers and SaveCustomers methods so they use a text file to read and write a List<> of Customer objects. Unless you moved it after downloading and installing the files for this book, the path for this file should be C:\C# 2012\Files\Customers.txt. Then, add code to the methods in the two forms so they use the CustomerDB class to read and write the text file.
- 3. Test the application by adding and deleting customers. To verify that the data is being saved to disk, stop the application and run it again. Or use a text editor like NotePad to open the file after a test run.

## Exercise 21-2 Work with a binary file

- 1. Use Windows Explorer to copy the directory named CustomerText from the previous exercise within the Chapter 21 directory. Then, rename that directory CustomerBinary, and open the project in that directory.
- 2. Modify the CustomerDB class so it uses a binary file named Customers.dat instead of a text file. Also, leave the signatures of the GetCustomers and SaveCustomers methods as they are so you won’t need to modify the code in the form class that calls these methods. Then, test the application by adding and deleting customers.

## How to work with XML files

XML is a standard way of storing data. Although XML is often used to exchange data between applications, particularly web-based applications, it can also be used to store structured data in a file. In this chapter, you'll learn the basics of creating XML documents, and you'll learn how to store those documents in a file.

- An introduction to XML ........................ 686
- An XML document .............................. 686
- XML tags, declarations, and comments ......... 688
- XML elements ................................. 688
- XML attributes ............................... 690
- How to work with the XML Editor .............. 692
- How to create a new XML file ................. 692
- How to open an existing XML file ............. 692
- How to edit an XML file ...................... 692
- How to work with XML ......................... 694
- How to use the XmlWriter class ............... 694
- Code that writes an XML document ............. 696
- How to use the XmlReader class ............... 698
- How the XmlReader class reads nodes .......... 700
- Code that reads an XML document .............. 702
- A class that works with an XML file .......... 702
- Perspective .................................. 706

## An introduction to XML

This topic introduces you to the basics of XML. Here, you’ll learn what XML is, how it is used, and the rules you must follow to create a simple XML document.

## An XML document

XML (Extensible Markup Language) is a standard way to structure data by using tags that identify each data element. In some ways, XML is similar to HTML, the markup language that’s used to format HTML documents on the World Wide Web. As a result, if you’re familiar with HTML, you’ll have no trouble learning how to create XML documents.

Figure 22-1 shows a simple XML document that contains data for three products. Each product has a code, description, and price. In the next two figures, you’ll learn how the tags in this XML document work. But even without knowing those details, you can pick out the code, description, and price for each of the three products represented by this XML document.

XML was designed as a way to structure data that’s sent over the World Wide Web. When you use .NET to develop web applications, though, you don’t have to deal directly with XML. Instead, the .NET Framework classes handle the XML details for you.

Besides its use for web applications, XML is used internally throughout the .NET Framework to store data and to exchange data between various components of the Framework. In particular, the database features described in section 4 rely on XML. When you retrieve data from a database, for example, the .NET Framework converts the data to XML. However, since this is done automatically, the programmer doesn’t have to deal with XML directly.

You can also use XML files as an alternative to the text and binary files described in chapter 21. Later in this chapter, for example, you’ll learn how to create a ProductDB class for the Product Maintenance application that uses an XML file.

## Data for three products

| Code | Description | Price |
|---|---|---|
| A4CS | Murach's ASP.NET 4 with C# 2010 | 58.50 |
| JAVA | Murach's Java Programming | 56.50 |
| CS10 | Murach's C# 2010 | 56.50 |

## An XML document that contains the data shown above

```
<?xml version="1.0" encoding="utf-8" ?>
<!--Product data-->
<Products>
<Product Code="A4CS">
<Description>Murach's ASP.NET 4 with C# 2010</Description>
<Price>58.50</Price>
</Product>
<Product Code="JAVA">
<Description>Murach's Java Programming</Description>
<Price>56.50</Price>
</Product>
<Product Code="CS10">
<Description>Murach's C# 2010</Description>
<Price>56.50</Price>
</Product>
</Products>
```

## Description

- * XML, which stands for Extensible Markup Language, provides a method of structuring data using special tags.
- * The XML document in this figure contains data for three products. Each product has an attribute named Code and elements named Description and Price, which you'll learn more about in the next two figures.
- * XML can be used to exchange data between different systems, especially via the Internet.
- * Many .NET classes, particularly the database and web classes, use XML internally to store or exchange data.
- * XML documents that are stored in a file can be used as an alternative to binary files, text files, or even database systems for storing data.
- * When XML is stored in a file, the file name usually has an extension of xml.
- * The .NET Framework includes several classes that let you read and write XML data. These classes are in the System.Xml namespace.
