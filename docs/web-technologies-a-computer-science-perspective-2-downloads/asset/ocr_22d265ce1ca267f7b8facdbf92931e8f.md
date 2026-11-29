```
<xsl:template match="/">
<html>
<head>
<title>
EmptyElement
</title>
</head>
<body>
<ul>
<li> </li>
...
</ul>
</body>
</html>
</xsl:template>
```

# FIGURE 7.27 XSLT template rule illustrating white space effects.

The XSLT text element can be used for this purpose. The content of this element must be character data (character and entity references may appear within the element, but all entity references must expand to character data). Instantiating a text element adds a text node containing the element's character data to the result tree. A key feature of the text element is that if it contains only white space, this white space is retained in the style sheet tree. Thus, if the content of the `ul` in the example of Figure 7.27 were

```
<ul>
<li> </li>
<li><xsl:text> </xsl:text></li>
</ul>
```

then the output would include

```
<ul><li></li>
 </li></ul>
```

The text element (as well as value-of) can also be used to turn off escaping of XML special characters. By default, when the result tree is output as an XML document, the XML processor escapes any less-than (<) or ampersand (&) characters appearing within text nodes (and certain other characters, such as greater than (>), may also be escaped). However, this default behavior prevents writing an entity reference such as &nbsp; into the result XML document. Instead, if a normal text node in the result tree contains this string of characters, a string such as &amp;nbsp; will be output to represent it. A browser will display this as &nbsp; rather than as a nonbreaking space.

To override this default behavior, the text and value-of elements provide a disable-output-escaping attribute. If the value yes is specified for this attribute, then the character data content of the text or value-of element will not be escaped when the result tree is converted to an XML document. So, to create an `li` element such that in the result XML document this element contains a reference to a nonbreaking space character, we could write