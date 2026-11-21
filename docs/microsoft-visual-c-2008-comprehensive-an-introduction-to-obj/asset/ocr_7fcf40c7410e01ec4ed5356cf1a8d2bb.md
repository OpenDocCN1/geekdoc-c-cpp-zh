# FORMATTING XML WITH XSL

XML documents do not contain formatting information. An application that uses an XML document must determine how to display data. For example, a desktop computer might display the same data differently than a wireless phone does. XSL Transformations (XSLT) is a standard for transforming XML documents into other formats. You can use XSLT to create stylesheets that specify how to render data stored in an XML document. For example, you can indicate that elements surrounded by specific tags will be displayed in different fonts and colors. You can also select only specific element types to display, or display the elements in sorted order. Programmers use the following phrase to describe the transformation process: “XSLT transforms an XML source tree into an XML result tree.”

Most popular browsers support XSLT, including Mozilla, Firefox, Opera version 9 and up, and Internet Explorer version 6 and up.

For example, suppose you have an XML file like the one in Figure 17-5. The file describes four employees. To keep this example simple, each employee has just two attributes—a name and an hourly pay rate. Comments have also been omitted to keep the example simple.

```
<?xml version = "1.0"?>
<?xml-stylesheet type="text/xsl" href="employeeStyle.xsl"?>
<employeeList>
<employee>
<name>Beaumont</name>
<hourlyPay>21.25</hourlyPay>
</employee>
<employee>
<name>Cunningham</name>
<hourlyPay>15.50</hourlyPay>
</employee>
<employee>
<name>Darnell</name>
<hourlyPay>18.95</hourlyPay>
</employee>
<employee>
<name>Edwards</name>
<hourlyPay>14.50</hourlyPay>
</employee>
</employeeList>
```

Figure 17-5 The employeeList.xml file

The shaded statement in the file links the employeeList data to a stylesheet named employeeStyle.xsl that will describe how to display the data. You could create additional stylesheets that display the data in different ways, and substitute their names in this statement.