
```xml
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

FIGURE 7.27 XSLT template rule illustrating white space effects.

The XSLT text element can be used for this purpose. The content of this element must be character data (character and entity references may appear within the element, but all entity references must expand to character data). Instantiating a text element adds a text node containing the element's character data to the result tree. A key feature of the text element is that if it contains only white space, this white space is retained in the style sheet tree. Thus, if the content of the `ul` in the example of Figure 7.27 were

```xml
<ul>
<li> </li>
<li><xsl:text> </xsl:text></li>
</ul>
```

then the output would include

```xml
<ul><li></li>
 </li></ul>
```

The text element (as well as value-of) can also be used to turn off escaping of XML special characters. By default, when the result tree is output as an XML document, the XML processor escapes any less-than (<) or ampersand (&) characters appearing within text nodes (and certain other characters, such as greater than (>), may also be escaped). However, this default behavior prevents writing an entity reference such as &nbsp; into the result XML document. Instead, if a normal text node in the result tree contains this string of characters, a string such as &amp;nbsp; will be output to represent it. A browser will display this as &nbsp; rather than as a nonbreaking space.

To override this default behavior, the text and value-of elements provide a disable-output-escaping attribute. If the value yes is specified for this attribute, then the character data content of the text or value-of element will not be escaped when the result tree is converted to an XML document. So, to create an `li` element such that in the result XML document this element contains a reference to a nonbreaking space character, we could write

```xml
<li>
<xsl:text
disable-output-escaping="yes">&amp;nbsp;</xsl:text>
</li>
```

The XML output corresponding to this XSLT fragment is

```xml
<li>&nbsp;</li>
```

as desired. Note carefully how this works: on input into the style sheet tree, the XSLT processor converts the reference &amp; to an ampersand character, so the text node stored in the style sheet tree contains the six-character string &nbsp;. If output escaping were not disabled, this would be output as &amp;nbsp;. On the other hand, if in the input XSLT document we had tried to use

```xml
<li>
<xsl:text
disable-output-escaping="yes">&nbsp;</xsl:text>
</li>
```

then an XSLT processing error would have occurred. This is because the nbsp entity is not defined for XSLT (it is defined as part of the XHTML DTD, which is why we can reference it within XHTML documents).

## 7.9.4 XML Result Document Formatting

The XML documents produced by XSLT thus far have been hard to read, largely because white space contained in the XSLT document has been lost. Also, we have not yet learned how to add an XML declaration and/or document type declaration to the XML result document. In this section we address these deficiencies.

Although white space can be preserved by inserting text elements in an XSLT document, doing so would make the XSLT document itself harder to read. Instead, if we would like to preserve most or all of the white space within an XSLT document, we can use the following approach. The XSL recommendation requires all XSL applications to recognize the attribute xml:space on all elements. Either preserve or default can be specified as the value of this attribute. If preserve is specified for an element (either XSLT or non-XSLT), then white space within that element and its descendants will be preserved (unless a descendant overrides this setting for itself and its descendants by specifying default for its xml:space attribute). So simply adding the attribute specification

```xml
xml:space="preserve"
```

to the transform (root) element of an XSLT document causes the XSLT processor to preserve all white space within the document, which can greatly improve the formatting of the XSL result document. For example, with this simple change to the XSLT document of Figure 7.17 and Figure 7.22 (producing a file RSStoHTML3.xsl), the ul element of the output produced becomes (I have wrapped the a elements for readability, but all other white space was produced by the XSLT processor):

```xml
<ul>

<li>
<a title="Were you aware that example.com is not
href="http://www.example.org/">
Announcing a Sibling Site!</a>
</li>

<li>
<a title="Our new RSS feed is up. Visit us today!"
href="http://www.example.net/">
We're up!
</a>
</li>

</ul>
```

The indentation still does not appear to be perfect: the li elements are indented less than the ul element, whereas they should be indented more. We can see the reason for this if we look closely at the XSLT markup of Figure 7.22: the indentation produced is identical to the indentation of the templates in the XSLT document. So we could further improve the output indentation by simply modifying the indentation of these XSLT templates.

Finally, XSLT provides an output element, which can be used to control several aspects of the XML result document. If this element appears in an XSLT document, it is generally the first child of the root element transform. Here is an example output element appropriate for producing an XHTML 1.0 Strict document having no XML declaration (the RSStoXHTML3.xsl file includes this element):

```xml
<xsl:output
method="xml"
version="1.0"
encoding="UTF-8"
doctype-public="-//W3C//DTD XHTML 1.0 Strict//EN"
doctype-system="http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd"
omit-xml-declaration="yes"
/>
```

The version attribute specifies the version of XML to be followed in generating the result XML document, and encoding the character encoding that should be used when generating the document. If an XML declaration was included in the output (the default, which is overridden in this example), these values would be included in it. The doctype-public and doctype-system attributes specify the public and system identifiers, respectively, to be used in the document type declaration. This example element causes the XML result document to begin with (split onto multiple lines for readability):

```xml
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
```

There are many more programming-type features in XSLT, such as conditional and loop processing capabilities, sorting, number generation, and so on. But the basic features we have covered are sufficient to perform many interesting transformations and should give you a good basis for further study.

## 7.10 Displaying XML Documents in Browsers

At this point, we've covered several core XML technologies—DOM, SAX, XPath, and XSLT—from a server-side perspective. Web browsers also offer various levels of support for XML processing. Because such browser support is not uniform and this capability does not seem to be in widespread use on the Web at this time, I will cover browser support for XML only briefly here.

First, there is a standard mechanism for associating style information (either CSS or XSLT) with XML documents via an XML processing instruction. A processing instruction is a special XML tag that has a syntax similar to that of an XML declaration: the tag begins with `<?` and ends with `?>`. Semantically, a processing instruction is viewed by an XML application as an instruction to the application itself rather than as part of the markup and character data contained in the document. Each processing instruction begins with a name known as the *target* of the processing instruction and may contain other character data as well.

The processing instruction used to associate style information with an XML document has target `xml-stylesheet`. An example of a document that uses this processing instruction to associate an XML document with an XSLT document is given in Figure 7.28. The character data in this instruction has the appearance of attribute specifications, although the "attribute" values are parsed slightly different (most entity references are not allowed in these values, for example). The "attributes" in a processing instruction are therefore referred to as *pseudo-attributes*. For the most part, the pseudo-attributes that are allowed in an `xml-stylesheet` are the same as the attributes that may appear in a HTML `link` element that specifies stylesheet for its `rel` attribute, and each pseudo-attribute has the same meaning as its associated `link` attribute (see [W3C-XML-STYLE-1.0] for full details). Thus, in the example of Figure 7.28, the processing instruction indicates that a document of MIME type `text/xsl` should be loaded from the (relative) URL `HelloWorld.xsl`. Although text/xsl is not an IANA-registered MIME type (as I write this), it is recognized by both Mozilla 1.4 and IE6 as representing XSLT documents.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="HelloWorld.xsl"?>
<message>Hello World!</message>
```

FIGURE 7.28 XML document containing an xml-stylesheet processing instruction that associates the XML document with an XSLT document.
