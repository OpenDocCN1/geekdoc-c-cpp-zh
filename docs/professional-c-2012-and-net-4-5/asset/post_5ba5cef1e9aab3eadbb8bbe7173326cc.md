
```
<booktitle>A Really Great Book</booktitle>
<showtext>This came from the ShowText method!</showtext>
</discbook>
</book>
```

In this example, you define a new class, BookUtils, which has one rather useless method that returns the string This came from the ShowText method! In the button3_Click event, you create the XPathDocument and XslTransform objects. In a previous example, you loaded the XML document and the transform document directly into the XslCompiledTransform object. This time, you use the XPathNavigator to load the documents.

Next, you need to write the following:

```
XslArgumentList argBook=new XslArgumentList();
BookUtils bu=new BookUtils();
argBook.AddExtensionObject("urn:XslSample",bu);
```

This is where you create the XslArgumentList object. You create an instance of the BookUtils object, and when you call the AddExtensionObject method, you pass in a namespace for your extension and the object from which you want to be able to call methods. When you make the Transform call, you pass in the XslArgumentList (argBook), along with the XPathNavigator and the XmlWriter object you made.

The following is the booksarg.xsl document (based on books.xsl):

```
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
xmlns:bookUtils="urn:XslSample">
<xsl:output method="xml" indent="yes"/>
<xsl:template match="/">
<xsl:element name="books">
<xsl:apply-templates/>
</xsl:element>
</xsl:template>
<xsl:template match="bookstore">
<xsl:apply-templates select="book"/>
</xsl:template>
<xsl:template match="book">
<xsl:element name="discbook">
<xsl:element name="booktitle">
<xsl:value-of select="title"/>
</xsl:element>
<xsl:element name="showtext">
<xsl:value-of select="bookUtils:ShowText()"/>
</xsl:element>
</xsl:element>
</xsl:template>
</xsl:stylesheet>
```

The two important new lines are highlighted. First, you add the namespace that you created when you added the object to XsltArgumentList. Then, when you want to make the method call, you use standard XSLT namespace-prefixing syntax and make the method call.

Another way you could have accomplished this is with XSLT scripting. You can include C#, Visual Basic, and JavaScript code in the stylesheet. The great thing about this is that unlike current .NET implementations, the script is compiled at the XslTransform.Load call; this way, you are executing already compiled scripts.

Go ahead and modify the previous XSLT file in this way. First, you add the script to the stylesheet. You can see the following changes in bookscript.xsl:

```
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
 xmlns:msxsl="urn:schemas-microsoft-com:xslt"
 xmlns:user="http://www.wrox.com"
>
<msxsl:script language="C#" implements-prefix="user">
 string ShowText()
 {
 return "This came from the ShowText method!";
 }
</msxsl:script>
<xsl:output method="xml" indent="yes"/>
<xsl:template match="/">
 <xsl:element name="books">
  <xsl:apply-templates/>
 </xsl:element>
 <xsl:template>
  <xsl:template match="bookstore">
   <xsl:apply-templates select="book"/>
  </xsl:template>
  <xsl:template match="book">
   <xsl:element name="booktitle">
    <xsl:element name="title">
     <xsl:value-of select="title"/>
    </xsl:element>
   </xsl:element>
  </xsl:template>
 </xsl:template>
</xsl:stylesheet>
```

As before, the changes are highlighted. You set the scripting namespace, add the code (which was copied and pasted in from Visual Studio .NET IDE), and make the call in the stylesheet. The output is the same as that of the previous example.

## Debugging XSLT

Visual Studio 2012 has the capability to debug transforms. You can actually step through a transform line by line, inspect variables, access the call stack, and set breakpoints just as if you were debugging C# source code. You can debug a transform in two ways: by just using the stylesheet and input XML file or by running the application to which the transform belongs.

## Debugging without the Application

When you first start creating the transforms, sometimes you don't want to run through the entire application. You may just want to get a stylesheet working. Visual Studio 2012 enables you to do this using the XSLT editor.

Load the books.xsl stylesheet into the Visual Studio 2012 XSLT editor. Set a breakpoint on the following line:

```
<xsl:value-of select="title"/>
```

Next, select the XML menu and then Debug XSLT. You will be asked for the input XML document. This is the XML that you want transformed. Under the default configuration, the next thing you will see is shown in Figure 34-4.

![](img/9fdff676649c44eb6299d9627f96c2c3_1079_0.png)

### FIGURE 34-4

Now that the transform has been paused, you can explore almost all the same debug information you can when debugging source code. Notice that the debugger is displaying the XSLT, the input document with the current element highlighted, and the output of the transform. Now you can step through the transform line by line. If your XSLT had any scripting, you could also set breakpoints in the scripts and have the same debugging experience.

## Debugging with the Application

If you want to debug a transform and the application at the same time, then you have to make one small change when you create the XslCompiledTransform object. The constructor has an overload that takes a Boolean as a parameter. This parameter is enableDebug. The default is false, which means that even if you have a breakpoint set in the transform, if you run the application code that calls the transform, it will not break. If you set the parameter to true, the debugging information for the XSLT is generated and the breakpoint will be hit. Therefore, in the previous example, the line of code that created the XslCompiledTransform would change to this:

```
XslCompiledTransform trans = new XslCompiledTransform(true);
```

Now when the application is run in debug mode, even the XSLT will have debug information and you again have the full Visual Studio debugging experience in your stylesheets.

To summarize, the key thing to keep in mind when performing transforms is to remember to use the proper XML data store. Use XPathDocument if you do not need editing capabilities, XmlDataDocument if you are getting your data from ADO.NET, and XmlDocument if you need to be able to edit the data. In each case, you are dealing with the same process.

## XML AND ADO.NET

XML is the glue that binds ADO.NET to the rest of the world. ADO.NET was designed from the ground up to work within the XML environment. XML is used to transfer the data to and from the data store and the application or web page. Because ADO.NET uses XML as the transport in remoting scenarios, data can be exchanged with applications and systems that are not even aware of ADO.NET. Because of the importance of XML in ADO.NET, some powerful features in ADO.NET allow the reading and writing of XML documents. The System.Xml namespace also contains classes that can consume or utilize ADO.NET relational data.

The database used for the examples is from the AdventureWorksLT sample application. The sample database can be downloaded from codeplex.com/SqlServerSamples. Note that there are several versions of the AdventureWorks database. Most will work, but the LT version is simplified and more than adequate for the purposes of this chapter.

## Converting ADO.NET Data to XML

The first example uses ADO.NET, streams, and XML to pull some data from the database into a DataSet, load an XmlDocument object with the XML from the DataSet, and load the XML into a text box. To run the next few examples, you need to add the following using statements:

```
using System.Data;
using System.Xml;
using System.Data.SqlClient;
using System.IO;
```

The connection string is defined as a module-level variable:

```
string _connectString = "Server=.\\SQLExpress;
Database=AdventureWorksLT;Trusted_Connection=Yes";
```

The ADO.NET samples have a DataGrid object added to the forms. This enables you to see the data in the ADO.NET DataSet because it is bound to the grid, as well as the data from the generated XML documents that you load in the text box. The code for the first example follows. The first step in the examples is to create the standard ADO.NET objects to produce a DataSet object. After the data set has been created, it is bound to the grid (frmADO20.cs):

```
private void button1_Click(object sender, EventArgs e)
{
    XmlDocument doc = new XmlDocument();
    DataSet da = new DataSet("XMLProducts");
    SqlConnection conn = new SqlConnection(_connectString);
    SqlDataAdapter da = new SqlDataAdapter(
    "SELECT Name, StandardCost FROM SalesLT.Product", conn);
    //fill the dataset
    da.Fill(ds, "Products");
    //load data into grid
    dataGridView1.DataSource = ds.Tables["Products"];
}
```

After you create the ADO.NET objects and bind to the grid, you instantiate a MemoryStream object, a StreamReader object, and a StreamWriter object. The StreamReader and StreamWriter objects will use the MemoryStream to move the XML around:

```
MemoryStream memStrm=new MemoryStream();
StreamReader strmRead=new StreamReader(memStrm);
StreamWriter strmWrite=new StreamWriter(memStrm);
```

You use a MemoryStream so that you don't have to write anything to disk; however, you could have used any object that was based on the Stream class, such as FileStream.

This next step is where the XML is generated. You call the WriteXml method from the DataSet class. This method generates an XML document. WriteXml has two overloads: one takes a string with the file path
