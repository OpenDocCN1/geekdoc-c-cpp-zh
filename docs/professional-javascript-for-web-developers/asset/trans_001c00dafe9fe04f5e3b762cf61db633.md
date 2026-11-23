

```
//skip
 } } 
 } 
 return new ActiveXObject(arguments.callee.activeXString); 
 }
```

除了签名不同之外，使用线程安全的XML DOM文档与使用普通类型的文档相同，如下所示：

```
var xsltdom = createThreadSafeDocument();
 xsltdom.async = false;
 xsltdom.load("employees.xslt");
```

创建并加载免线程DOM文档后，必须将其分配给XSL模板，XSL模板是另一个ActiveX对象。模板用于创建XSL处理器对象，然后可用于转换XML文档。同样，必须创建最合适的版本，如下所示：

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

可以使用createXSLTemplate()函数创建对象的最新版本，如本示例所示：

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

创建XSL处理器后，必须将要转换的节点分配给input属性。该值可以是文档或文档中的任何节点。对transform()的调用执行转换，并将结果作为字符串存储在output属性中。此代码复制了transformNode()提供的功能。

> XSL模板对象的3.0版和6.0版之间存在显著差异。在3.0中，input属性必须是完整的文档；使用节点会引发错误。在6.0中，可以使用文档中的任何节点。

使用XSL处理器可以对转换进行额外控制，并支持更高级的XSLT功能。例如，XSLT样式表接受可以作为局部变量传入和使用的参数。请考虑以下样式表：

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

此样式表定义了一个名为message的参数，然后将该参数输出到转换结果中。要设置message的值，请在调用transform()之前使用addParameter()方法。addParameter()方法接受两个参数：要设置的参数名称（由<xsl:param>的name属性指定）和要分配的值（通常是字符串，但也可以是数字或布尔值）。以下是示例：

```
processor.input = xmldoc.documentElement;
processor.addParameter("message", "Hello World!");
processor.transform();
```

为参数设置值后，输出将反映该值。

XSL处理器的另一项高级功能是能够设置操作模式。在XSLT中，可以使用mode属性为模板定义模式。定义模式后，除非<xsl:apply-templates>使用匹配的mode属性，否则模板不会运行。请考虑以下示例：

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

此样式表定义了一个mode属性设置为"title-first"的模板。在此模板中，首先输出员工的职位，其次输出员工姓名。要使用此模板，<xsl:apply-templates>元素的mode也必须设置为"title-first"。如果使用此样式表，默认情况下它与前一个样式表的输出相同，先显示员工姓名，再显示职位。但是，如果使用此样式表并使用JavaScript将mode设置为"title-first"，则首先输出员工的职位。可以在JavaScript中使用setStartMode()方法来实现，如下所示：

```
processor.input = xmldom;
processor.addParameter("message", "Hello World!");
processor.setStartMode("title-first");
processor.transform();
```

setStartMode()方法只接受一个参数，即要设置处理器的模式。与addParameter()一样，必须在调用transform()之前调用此方法。

如果打算使用同一样式表进行多次转换，可以在每次转换后重置处理器。调用reset()方法时，input和output属性将被清除，起始模式和任何指定的参数也将被清除。此方法的语法如下：

```
processor.reset(); //prepare for another use
```

由于处理器已编译XSLT样式表，因此与使用transformNode()相比，重复转换的速度更快。

> MSXML仅支持XSLT 1.0。由于Microsoft的重点已转移到.NET Framework，因此MSXML的开发已停止。预计在未来的某个时间点，JavaScript将能够访问XML和XSLT .NET对象。

## XSLTProcessor类型

Mozilla通过创建新类型在Firefox中实现了XSLT的JavaScript支持。XSLTProcessor类型允许开发人员以类似于Internet Explorer中XSL处理器的方式使用XSLT转换XML文档。自首次实现以来，Chrome、Safari和Opera都复制了该实现，使XSLTProcessor成为JavaScript支持的XSLT转换的事实标准。

与Internet Explorer实现类似，第一步是加载两个DOM文档，一个包含XML，另一个包含XSLT。之后，创建一个新的XSLTProcessor，并使用importStylesheet()方法将XSLT分配给它，如本示例所示：

```
var processor = new XSLTProcessor();
processor.importStylesheet(xsltdom);
```

最后一步是执行转换。可以通过两种不同的方式完成。如果要将完整的DOM文档作为结果返回，请调用transformToDocument()。也可以通过调用transformToFragment()将文档片段对象作为结果获取。一般来说，使用transformToFragment()的唯一原因是打算将结果添加到另一个DOM文档中。

使用transformToDocument()时，只需传入XML DOM，并将结果作为另一个完全不同的DOM使用。以下是示例：

```
var result = processor.transformToDocument(xmldom);
alert(serializeXml(result));
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_707_0.png)

XsltProcessorExample01.htm

transformToFragment()方法接受两个参数：要转换的XML DOM和应拥有生成片段的文档。这确保了新的文档片段在目标文档中有效。因此，可以通过将document作为第二个参数传入来创建片段并将其添加到页面中。请考虑以下示例：

```
var fragment = processor.transformToFragment(xmldom, document);
var div = document.getElementById("divResult");
div.appendChild(fragment);
```

XsltProcessorExample02.htm

在此，处理器创建由document对象拥有的片段。这使片段可以添加到页面中存在的<div>元素。

当XSLT样式表的输出格式为*xml*或*html*时，创建文档或文档片段非常合理。但是，当输出格式为*text*时，通常只想要转换的文本结果。不幸的是，没有直接返回文本的方法。当输出为*text*时调用transformToDocument()会返回一个完整的XML文档，但该文档的内容因浏览器而异。例如，Safari返回完整的HTML文档，而Opera和Firefox返回一个单元素文档，其输出作为元素的文本。

解决方案是调用transformToFragment()，它返回一个包含单个子节点的文档片段，该子节点包含结果文本。因此，可以使用以下代码获取文本：

```
var fragment = processor.transformToFragment(xmldom, document);
var text = fragment.firstChild.nodeValue;
alert(text);
```

此代码在每个支持的浏览器中工作方式相同，并正确返回仅来自转换的文本输出。

## 使用参数

XSLTProcessor还允许使用setParameter()方法设置XSLT参数，该方法接受三个参数：命名空间URI、参数本地名称和要设置的值。通常，命名空间URI为null，本地名称只是参数的名称。这

