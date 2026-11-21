
tell the operating system how to open the file. When the BinaryWriter object is ready, you can call the Write method to write contents to the binary file.

Similarly, to read from a binary file, you first create an instance of the BinaryReader class. The BinaryReader class provides several methods for reading; each is designed for reading a specific type of data.

The BinaryWriter and BinaryReader objects open unmanaged operating system resources, such as file handles. When you are done using these objects in your code, you should call the Dispose method so that the unmanaged resources are correctly disposed. You can also use the using statement as shown in the previous exercise. The using statement automatically calls the Dispose method for you.

The following exercise shows you how to write data to a binary file and read data from a binary file.

## WRITE DATA TO A BINARY FILE AND READ DATA FROM A BINARY FILE

GET READY. To read and write binary files, perform the following steps:

- 1. Create a new project based on the Console Application template. Name the project as BinaryFiles.

- 2. In the Program.cs file, modify the code inside the Program class as follows:

```
static void Main(string[] args)
{
    string fileName = "data.bin";

    WriteBinaryFile(fileName);
    ReadBinaryFile(fileName);
}
```

```
static void WriteBinaryFile(string fileName)
{
    Int32 int32Data = 5;
    string stringData = "Sample String";
    Single singleData = 3.141f;
    bool boolData = true;

    using (BinaryWriter writer =
        new BinaryWriter(
        File.Open(fileName, FileMode.Create)))
    {
        writer.Write(int32Data);
        writer.Write(stringData);
        writer.Write(singleData);
        writer.Write(boolData);
    }
}
```

```
static void ReadBinaryFile(string fileName)
{
    if (File.Exists(fileName))
    {
        using (BinaryReader reader =
            new BinaryReader(
            File.Open(fileName, FileMode.Open)))
{
    Console.WriteLine(reader.ReadInt32());
    Console.WriteLine(reader.ReadString());
    Console.WriteLine(reader.ReadSingle());
    Console.WriteLine(reader.ReadBoolean());
}
}
```

- 3. Add the following using directive to your code:
-    using System.IO;
- 4. Click Project > Set as StartUp Project to set the project as the startup project.
- 5. Build and run the program (press Ctrl+F5) and then review the output in the console window.

This exercise writes four types of data to the binary file:

- An integer
- A string
- A floating point number
- A Boolean value

The order in which you read or write binary data is important. If you try to read a floating point number from a disk when the actual data stored is a string, you will get unexpected results.

The Write method of the BinaryWriter class provides several overrides to accommodate different data types. However, for BinaryReader (the return types are different for each read method), there are separate read methods, one for each data type.

The binary files contain binary data. You won't be able to read binary data using a plain text editor such as Notepad. Only programs that know how to decode the binary data will be able to read the binary files.

## Understanding XML Classes in the .NET Framework

XML (Extensible Markup Language) is a text-based format for representing structured data. As a business software developer, you must know how to work with XML because XML is widely used in applications that exchange information between organizations, Web site publishing, object serialization, remote procedure calls, and so on.

XML is a markup language developed by the World Wide Web Consortium (W3C). XML files contain data and metadata (information about the data stored). Data and metadata are stored in human readable format.

Similar to HTML (Hypertext Markup Language), XML uses tags to describe data. However, unlike HTML, the tags are not pre-defined. You can create your own tags depending on your application's need. For example, for storing a customer record, you can create tags such as Id, Name, Phone and so on.

Here's a concrete example to start with. This XML file represents data for two customers:

```
<?xml version="1.0" encoding="utf-8"?>
<!--Customer List-->
<Customers>
<Customer Id="ALFKI">
<CompanyName>Alfreds Futterkiste</CompanyName>
<Phone>030-0074321</Phone>
</Customer>
<Customer Id="EASTC">
<CompanyName>Eastern Connection</CompanyName>
<Phone>(171) 555-0297</Phone>
</Customer>
</Customers>
```

Even without knowing much about XML, you can understand the contents of this file just by looking at them. XML consists of tags (contained within angular brackets) and data. Tags always appear in pairs, with each opening tag matched by a closing tag (For example, <Customers> is an opening tag and </Customers> is a closing tag).

The first line of an XML document is the following XML declaration:

```
<?xml version="1.0" encoding="utf-8"?>
```

The XML tags that begin with the ? characters are called processing instructions. The <?xml processing instruction tells us that the document is an XML document, conforms to the XML version 1.0 specifications, and uses UTF-8 character set for its data elements.

An opening tag and closing tag together with their content is called an element. For example, here is a single XML element from the aforementioned document:

```
<Phone>030-0074321</Phone>
```

This defines an element with the name Phone whose value is 030-0074321. Elements can be nested but they cannot overlap. For example, the following XML is invalid because of the overlap between the CompanyName element and the Phone element.

```
<Customer Id="EASTC">
<CompanyName>Eastern Connection<Phone>
</Phone>(171) 555-0297</CompanyName>
</Customer>
</Customers>
```

XML documents are hierarchical in nature. Every XML document contains a single root element that contains all the other nodes. An XML document can be visualized as a tree of nodes as shown in Figure 5-4.

Elements can contain attributes. An attribute is placed inside the opening tag of the element. An attribute is a piece of data that further describes an element, as follows:

```
<Customer Id="ALFKI">
```

Here, the Customer element includes an attribute whose name is Id and whose value is ALFKI.

Finally, an XML document can contain comments. Comments start with the characters `<!--` and end with the characters `-->`.

### Figure 5-4 Hierarchical view of an XML document

![](img/dffabc14f44a2b5b1a21d178dc1bdeef_135_0.png)

## Reading and Writing XML Files

The XmlReader and XmlWriter classes provide methods to respectively read data from and write data to XML files.

There are many ways in which you can work with XML data. The classes to work with XML data are organized in the System.Xml namespace. This section focuses on the XmlReader and XmlWriter classes. These classes provide a fast, non-cached, and forward-only way to read or write XML data.

In the following exercise, you learn how to use XmlReader and XmlWriter to read and write XML data to a file named Customers.xml.

## READ AND WRITE AN XML FILE

GET READY. To read and write XML files, perform the following steps:

- 1. Create a new console application project named XmlReadWrite.

- 2. Add the following code to the Main method of the Program class:

```
static void Main(string[] args)
{
    string fileName = "Customers.xml";
    WriteXmlFile(fileName);
    ReadXmlFile(fileName);
}
```

```
static void WriteXmlFile(string fileName)
{
    XmlWriterSettings settings =
        new XmlWriterSettings();
    settings.Indent = true;
    settings.IndentChars = " ";
    settings.NewLineOnAttributes = true;

    using (XmlWriter writer =
        XmlWriter.Create(fileName, settings))
```

```
writer.WriteComment("Customer List");
writer.WriteStartElement("Customers");
writer.WriteStartElement("Customer");
writer.WriteAttributeString("Id", "ALFKI");
writer.WriteElementString("CompanyName", "Alfreds Futterkiste");
writer.WriteElementString("Phone", "030-0074321");
writer.WriteEndElement();
writer.WriteStartElement("Customer");
writer.WriteAttributeString("Id", "EASTC");
writer.WriteElementString("CompanyName", "Eastern Connection");
writer.WriteElementString("Phone", "(171) 555-0297");
writer.WriteEndElement();
writer.WriteEndElement();
writer.Flush();
}
```

**TAKE NOTE**

XmlWriter uses buffered input to improve performance. This means that XmlWriter maintains a small internal memory where it will collect the data as it arrives. When the XmlWriter has enough data to work with, it performs the actual disk-write operation. When you call the XmlWriter.Flush method, you instruct the XmlWriter to immediately transfer the contents of the internal buffer to the disk. Calling Flush before closing XmlWriter ensures that you don't lose any data that is still sitting in the buffer.

```
static void ReadXmlFile(string fileName)
{
using (XmlReader reader =
XmlReader.Create(fileName))
{
while (reader.Read())
{
if (reader.IsStartElement())
{
switch (reader.Name)
{
case "CompanyName":
if (reader.Read())
{
Console.Write(
"Company Name: {0}, ",
reader.Value);
break;
}
case "Phone":
if (reader.Read())
{
Console.WriteLine(
"Phone: {0}", reader.Value);
break;
}
}
}
}
}
}
```

- 3. Add the following using directive to the program:
- using System.Xml;

- 4. Build and run the program (press Ctrl+F5). You'll see a list of all the company names and their phone numbers in the console window.

The code in this exercise creates a new instance of the XmlWriter class as part of the WriteXmlFile method. The XmlWriter class provides methods to write XML comments,
