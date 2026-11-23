parameter to set (as specified in <xsl:param>$ name attribute) and the value to assign (most often a string, but it can be a number or Boolean as well). Here is an example:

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
 <xsl:apply-templates select="**" />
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