# Data for three products

| Code | Description | Price |
|---|---|---|
| A3CS | Murach's ASP.NET 3.5 with C# 2008 | 54.50 |
| JSE6 | Murach's Java SE 6 | 52.50 |
| CS08 | Murach's C# 2008 | 54.50 |

# An XML document that contains the data shown above

```
<?xml version="1.0" encoding="utf-8" ?>
<!- - Product data - ->
<Products>
    <Product Code="A3CS">
        <Description>Murach's ASP.NET 3.5 with C# 2008</Description>
        <Price>54.50</Price>
    </Product>
    <Product Code="JSE6">
        <Description>Murach's Java SE 6</Description>
        <Price>52.50</Price>
    </Product>
    <Product Code="CS08">
        <Description>Murach's C# 2008</Description>
        <Price>54.50</Price>
    </Product>
</Products>
```

# Description

+   - XML, which stands for Extensible Markup Language, is a method of structuring data using special tags.
+   - The XML document in this figure contains data for three products. Each product has an attribute named Code and elements named Description and Price, which you'll learn more about in the next two figures.
+   - XML can be used to exchange data between different systems, especially via the Internet.
+   - Many .NET classes, particularly the database and web classes, use XML internally to store or exchange data.
+   - XML documents that are stored in a file can be used as an alternative to binary files, text files, or even database systems for storing data.
+   - When XML data is stored in a file, the file name usually has an extension of .xml.
+   - The .NET Framework includes several classes that let you read and write XML data. These classes are in the System::Xml namespace.