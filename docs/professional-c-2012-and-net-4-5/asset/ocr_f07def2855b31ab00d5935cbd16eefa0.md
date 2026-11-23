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