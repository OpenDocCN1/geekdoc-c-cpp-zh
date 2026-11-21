
If you remove the following tag pair from the employeeStyle.xsl document, you see only the first employee's data in the table instead of all of them:
<xsl:for-each select="employeeList/employee">
</xsl:for-each>

![](img/eb7f478c8faf5839c481ed4df6f56c8b_796_0.png)

![](img/eb7f478c8faf5839c481ed4df6f56c8b_796_1.png)

You can also filter what is displayed from the XML file by adding filter operators to a stylesheet to define criteria in the select attribute in for-each statements. Filter operators work like if statements in C#. For example, you might write the following to select only employees whose hourlyPay value is greater than 16.00:

```
<xsl:for-each select="employeeList/employee[hourlyPay &gt; 16.00]">
```

> NOTE
> The file that produces Figure 17-9 uses the employeeList.xml file as Student Disk as employeeStyle2.xml.

| Last name | Pay rate |
| --- | --- |
| Beaumont | 21.25 |
| Darnell | 18.95 |

Figure 17-9 shows the output when this statement is substituted for the existing for-each statement in the employeeStyle.xsl stylesheet.

The legal filter operators are:

- == (equal)
- != (not equal)
- &lt; (less than)
- &gt; (greater than)

Notice that the less-than and greater-than operators begin with an ampersand and end with a semicolon. The greater-than (>) and less-than (<) operators that you used in C# are not used because they would be misinterpreted as tag delimiters.

> NOTE Because the XML documents in this chapter are short, you can write and modify them without too much trouble using a simple text editor like Notepad. However, if you need to use XML extensively, you might want to acquire a professional XML editor. Professional editors color-code your syntax, notify you of errors and inconsistencies, and automatically add a closing tag when you write an opening tag.

## TWO TRUTHS AND A LIE: FORMATTING XML WITH XSL

- 1. XSL Transformations (XSLT) can be used to create stylesheets that specify how to render data stored in an XML document.
- 2. W3C is a standard for formatting XML documents.
- 3. A for-each statement in an XSLT stylesheet selects attributes from an XML document to display; XSLT filter operators are similar to if statements in C#.

## CREATING AND READING AN XML FILE USING C#

The employeeList.xml file in Figure 17-5 contains only four employees, and each has only two data fields. A business might have hundreds of employees, and might maintain dozens of pieces of data for each of them. Creating a more realistic XML data file in a text editor would be a time-consuming and inefficient task. Fortunately, you have several options for generating XML files automatically. One way is to write an interactive C# program that accepts data from a user and generates an XML file from the data.

For example, Figure 17-10 contains a simple Product class that can store product information for a company. The class contains two data fields that hold a product ID and price, and two properties. The class is similar to many you have seen in this book.

```
public class Product
{
    private int id;
    private double price;
    public int Id {get; set;}
    public double Price {get; set;}
}
```

Figure 17-10 The Product class

Figure 17-11 contains a program that declares an array of five Products and, in the first shaded statement, declares an XmlSerializer that can be used to write the data to an XML file. The XmlSerializer class serializes and deserializes objects to and from XML documents. XML serialization is the process of converting an object's public properties and fields to XML. XML deserialization re-creates objects from XML. The argument to the XmlSerializer constructor is the value returned by getting the data type for the Product array.

```
using System;
public class CreateXML
{
    public static void Main()
    {
        const int MAX = 5;
        Product[] prod = new Product[MAX];
        System.IO.StreamWriter prodFile =
            new System.IO.StreamWriter("Products.xml");
        System.Xml.Serialization.XmlSerializer writer =
            new System.Xml.Serialization.XmlSerializer(
            prod.GetType());
        for(int x = 0; x < MAX; ++x)
        {
            prod[x] = new Product();
            Console.Write(
                "Enter a product ID number ");
            prod[x].Id = Convert.ToInt32(Console.ReadLine());
            Console.Write("Enter the price ");
            prod[x].Price = Convert.ToDouble(Console.ReadLine());
        }
        writer.Serialize(prodFile, prod);
        prodFile.Close();
    }
}
```

Figure 17-11 The CreateXML class

> NOTE In Chapter 13, you learned that serialization is the process of converting an object's properties and fields to streams of bytes. In that chapter, you used the Serialize() method to save objects to files.

> NOTE In the program shown in Figure 17-11, the Products.xml file is created in the same folder as the program. You can use a relative path to refer to a different path if you wanted it stored elsewhere.

NOTE: To use the code in Figure 17-11 in a professional application, you would want to handle several possible exceptions. For example, if the file Products.xml already exists and is read-only, or if the disk is too full to accommodate the new file, an IOException is thrown. If the pathname is too long, a PathTooLongException is thrown. Exception handling is omitted from this example to keep it simple.

In the for loop in the CreateXML program, each Product is created, and the user is prompted for values for the ID and price. After the array is filled, the XML file is created using the second shaded statement in the figure.

Figure 17-12 shows a typical program execution, and Figure 17-13 shows the generated file when it is opened in Notepad.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_799_0.png)

Figure 17-12 Typical execution of the CreateXML program

![](img/eb7f478c8faf5839c481ed4df6f56c8b_799_1.png)

Figure 17-13 The Products.xml file created in the execution in Figure 17-12

In the Products.xml file in Figure 17-13, notice that the root element tags are <ArrayOfProduct> and </ArrayOfProduct>, that each Product has its own set of tags, and that each field also has its own set of tags. Also notice that the xml version code and the reference to www.w3.org were generated automatically. Creating an XML file with C# is far more convenient than typing an XML file into a text editor.

> Another option to generate an XML data file is to enter data into a database program, read it into a C# program, and create the XML file there. Still another option is to enter data into a database program, such as Microsoft Access, and use an add-in that comes with the program, or use one that you can purchase from a third party or download from the Web. The add-in program converts the database file to XML automatically without going through your C# program.

## READING AN XML FILE USING C#

You can serialize an XML file, and you can also deserialize one, or convert it back into an object. You can read from an XML file in C# using the Deserialize() method. Figure 17-14 contains a ReadXML program. After an array of Products is declared and the reader and file are identified, the Deserialize() method is used in the shaded statement to deserialize the file and cast the returned objects into the array of Products.

```
using System;
public class ReadXML
{
    public static void Main()
    {
        const int MAX = 5;
        Product[] prod = new Product[MAX];
        System.Xml.Serialization.XmlSerializer reader = new
        System.Xml.Serialization.XmlSerializer(prod.GetType());
        System.IO.StreamReader file =
        new System.IO.StreamReader("Products.xml");
        prod = (Product[]) reader.Deserialize(file);
        Console.WriteLine("{0} {1}", "ID", "Price");
        for(int x = 0; x < MAX; ++x)
        Console.WriteLine("{0} {1, 5}", prod[x].Id, prod[x].Price);
    }
}
```

Figure 17-14 The ReadXML program

Figure 17-15 shows the results when the ReadXML program is used with the file created in Figure 17-13. The records that were stored in the Products.xml file are stored in the array and displayed in a for loop. The extraneous XML statements are discarded, and only the significant tagged data is brought into the program.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_800_0.png)

Figure 17-15 Output of the ReadXML program
