```
</e5 />
</e3>
</ns1:e2>
</e1>
```

7.3. Rewrite the JavaScript function makeCollapsible() of Figure 5.15 as an equivalent Java method. Specifically, assume that you are writing a Java method makeCollapsible() for a class that contains an instance variable document of type org.w3c.dom.Document. Also assume that this variable has been initialized with a DOM document before your method is called. Your method should perform the same operations on document as are performed by the JavaScript function on window.document.

7.4. Write an ignorableWhitespace() method that will cause its SAX event-handling class to treat ignorant white space exactly as it treats any other character data.

7.5. Is the XPath expression / a location step or not? Explain.

+   7.6. Describe in English the node list represented by each of the following XPath expressions.
+   (a) child::*
+   (b) child::text()
+   (c) child::child
+   (d) child
+   (e) descendant::p[self::node()="Blah!"]
+   (f) descendant::p[div][span]
+   (g) descendant::p[div][span][position()=1]
+   (h) ancestor::p/div
+   (i) ancestor::p[div][position()=1]
+   (j) /div[@id="div4"]
+   (k) //div[@id="div4"]
+   (l) //div[@id="div4"]
+   (m) //div[@id="div4" or p]
+   (n) //div[@id="div4"]|p

7.7. Write an XPath expression that produces a list of all of the attribute nodes for all of the children of the context node that have an attribute with name id.

7.8. What is the output if the XSLT transform

```
<xsl:transform version="1.0"
xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
xmlns="http://www.example.org/UnrealNamespace">
<xsl:template match="/">
<ohYeah>
<xsl:apply-templates select="next/item" />
<xsl:apply-templates select="previous/item" />
</ohYeah>
</xsl:template>
<xsl:template match="item">
<xsl:copy-of select="." />
</xsl:template>
</xsl:transform>
```