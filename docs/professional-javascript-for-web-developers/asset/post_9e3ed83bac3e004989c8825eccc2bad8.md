

```
//skip
 } } 
 } 
 return new ActiveXObject(arguments.callee.activeXString); 
 }
```

Aside from the different signature, using a thread-safe XML DOM document is the same as using the normal kind, as shown here:

```
var xsltdom = createThreadSafeDocument();
 xsltdom.async = false;
 xsltdom.load("employees.xslt");
```

After the free-threaded DOM document is created and loaded, it must be assigned to an XSL template, which is another ActiveX object. The template is used to create an XSL processor object that can then be used to transform an XML document. Once again, the most appropriate version must be created, like this:

![](img/aa3758c8bb399783ef1ddf650540c2c3_703_0.png)

```
function createXSLTemplate(){
 if (typeof arguments.callee.activeXString == "string"){
 var versions = ["MSXML2.XSLTemplate.6.0",
 "MSXML2.XSLTemplate.3.0",
 "MSXML2.XSLTemplate"];

 var i, len;
 for (i=0,len=versions.length; i < len; i++){
 try {
 new ActiveXObject(versions[i]);
 arguments.callee.activeXString = versions[i];
 break;
 } catch (ex) {
 //skip
 }
 }
 }

 return new ActiveXObject(arguments.callee.activeXString);
 }
```

You can use the createXSLTemplate() function to create the most recent version of the object, as in this example:

```
var template = createXSLTemplate();
 template.stylesheet = xsltdom;

 var processor = template.createProcessor();
```

```
processor.input = xmldom;
processor.transform();
var result = processor.output;
```

When the XSL processor is created, the node to transform must be assigned to the input property. This value may be a document or any node within a document. The call to transform() executes the transformations and stores the result in the output property as a string. This code duplicates the functionality available with transformNode().

> There is a significant difference between the 3.0 and 6.0 versions of the XSL template object. In 3.0, the input property must be a complete document; using a node throws an error. In 6.0, you may use any node in a document.

Using the XSL processor allows extra control over the transformation and provides support for more advanced XSLT features. For example, XSLT style sheets accept parameters that can be passed in and used as local variables. Consider the following style sheet:

![](img/aa3758c8bb399783ef1ddf650540c2c3_704_0.png)

```
<?xml version="1.0"?>
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
<xsl:output method="html" />
<xsl:param name="message" />
<xsl:template match="/">
<ul>
<xsl:apply-templates select="*" />
<li><xsl:value-of select="$message" /></li>
</xsl:template>
<xsl:template match="employee">
<li><xsl:value-of select="name" />, <em><xsl:value-of select="title" /></em></li>
</xsl:template>
</xsl:stylesheet>
```

This style sheet defines a parameter named message and then outputs that parameter into the transformation result. To set the value of message, you use the addParameter() method before calling transform(). The addParameter() method takes two arguments: the name of the parameter to set (as specified in the name attribute of <xsl:param>) and the value to assign (most often a string, but it can be a number or Boolean as well). Here is an example:

```
processor.input = xmldoc.documentElement;
processor.addParameter("message", "Hello World!");
processor.transform();
```

When you set a value for the parameter, the output will reflect the value.

Another advanced feature of the XSL processor is the capability to set a mode of operation. In XSLT, it's possible to define a mode for a template using the mode attribute. When a mode is defined, the template isn't run unless <xsl:apply-templates> is used with a matching mode attribute. Consider the following example:

```
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
 <xsl:output method="html" />
 <xsl:param name="message" />
 <xsl:template match="/">
 <ul>
 <xsl:apply-templates select="*" />
 </ul>
 <p><xsl:value-of select="$message" /></p>
 </xsl:template>
 <xsl:template match="employee">
 <li><xsl:value-of select="name" />, <em><xsl:value-of select="title" /></em></li>
 </xsl:template>
 <xsl:template match="employee" mode="title-first">
 <li><em><xsl:value-of select="title" /></em>, <xsl:value-of select="name" /></li>
 </xsl:template>
</xsl:stylesheet>
```

This style sheet defines a template with its mode attribute set to "title-first". Inside of this template, the employee's title is output first, and the employee name is output second. In order to use this template, the <xsl:apply-templates> element must have its mode set to "title-first" as well. If you use this style sheet, it has the same output as the previous one by default, displaying the employee name first and the position second. If, however, you use this style sheet and set the mode to "title-first" using JavaScript, it outputs the employee's title first. This can be done in JavaScript using the setStartMode() method as shown here:

```
processor.input = xmldom;
processor.addParameter("message", "Hello World!");
processor.setStartMode("title-first");
processor.transform();
```

The setStartMode() method accepts only one argument, which is the mode to set the processor to. Just as with addParameter(), this must be called before transform().

If you are going to do multiple transformations using the same style sheet, you can reset the processor after each transformation. When you call the reset() method, the input and output properties are cleared, as well as the start mode and any specified parameters. The syntax for this method is as follows:

```
processor.reset(); //prepare for another use
```

Because the processor has compiled the XSLT style sheet, it is faster to make repeat transformations versus using transformNode().

> MSXML supports only XSLT 1.0. Development on MSXML has stopped since Microsoft's focus has shifted to the .NET Framework. It is expected that, at some point in the future, JavaScript will have access to the XML and XSLT .NET objects.

## The XSLTProcessor Type

Mozilla implemented JavaScript support for XSLT in Firefox by creating a new type. The XSLTProcessor type allows developers to transform XML documents by using XSLT in a manner similar to the XSL processor in Internet Explorer. Since it was first implemented, Chrome, Safari, and Opera have copied the implementation, making XSLTProcessor into a de facto standard for JavaScript-enabled XSLT transformations.

As with the Internet Explorer implementation, the first step is to load two DOM documents, one with the XML and the other with the XSLT. After that, create a new XSLTProcessor and use the importStylesheet() method to assign the XSLT to it, as shown in this example:

```
var processor = new XSLTProcessor();
processor.importStylesheet(xsltdom);
```

The last step is to perform the transformation. This can be done in two different ways. If you want to return a complete DOM document as the result, call transformToDocument(). You can also get a document fragment object as the result by calling transformToFragment(). Generally speaking, the only reason to use transformToFragment() is if you intend to add the results to another DOM document.

When using transformToDocument(), just pass in the XML DOM and use the result as another completely different DOM. Here's an example:

```
var result = processor.transformToDocument(xmldom);
alert(serializeXml(result));
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_707_0.png)

XsltProcessorExample01.htm

The transformToFragment() method accepts two arguments: the XML DOM to transform and the document that should own the resulting fragment. This ensures that the new document fragment is valid in the destination document. You can, therefore, create the fragment and add it to the page by passing in document as the second argument. Consider the following example:

```
var fragment = processor.transformToFragment(xmldom, document);
var div = document.getElementById("divResult");
div.appendChild(fragment);
```

XsltProcessorExample02.htm

Here, the processor creates a fragment owned by the document object. This enables the fragment to be added to a <div> element that exists in the page.

When the output format for an XSLT style sheet is either *xml* or *html*, creating a document or document fragment makes perfect sense. When the output format is *text*, however, you typically just want the text result of the transformation. Unfortunately, there is no method that returns text directly. Calling transformToDocument() when the output is *text* results in a full XML document being returned, but the contents of that document are different from browser to browser. Safari, for example, returns an entire HTML document, whereas Opera and Firefox return a one-element document with the output as the element's text.

The solution is to call transformToFragment(), which returns a document fragment that has a single child node containing the result text. You can, therefore, get the text by using the following code:

```
var fragment = processor.transformToFragment(xmldom, document);
var text = fragment.firstChild.nodeValue;
alert(text);
```

This code works the same way for each of the supporting browsers and correctly returns just the text output from the transformation.

## Using Parameters

The XSLTProcessor also allows you to set XSLT parameters using the setParameter() method, which accepts three arguments: a namespace URI, the parameter local name, and the value to set. Typically, the namespace URI is null, and the local name is simply the parameter's name. This
