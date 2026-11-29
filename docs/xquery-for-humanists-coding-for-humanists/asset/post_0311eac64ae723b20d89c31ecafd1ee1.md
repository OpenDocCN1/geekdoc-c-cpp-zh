
```
<dc:title xmlns:dc="http://purl.org/dc/terms">War and Peace</dc:title>
```

In this example, we declare the namespace URI for the Dublin Core terms (http://purl.org/dc/terms) with an abbreviated prefix (dc). We then use that prefix whenever we refer to one of the elements in the Dublin Core vocabulary, such as title, which in this example is the local name for the <dc:title> element. The choice of the namespace prefix is actually arbitrary. We could have selected a prefix like “dubCore” instead. What really matters is the namespace URI, not the prefix. This means you might see different prefixes being used in different XML documents for the same namespace. However, you’ll generally find certain prefixes have become conventional, and unless you have solid reasons for doing otherwise, you should use them to avoid confusion.

Speaking of confusion, let’s get down to some of the key causes of confusion arising from namespaces. Imagine this scenario: You are using XPath to find an element in your document, but you’re getting no results. You know that your XPath uses the correct path and element name, so what could be causing the problem? Most likely, the answer is that you’ve forgotten to account for the element’s namespace; adding the correct namespace prefix will solve the problem. Also, you might have entered the namespace URI incorrectly; a single missing or wrong character can throw off your query. In the chapter on XPath, we will cover a useful technique for troubleshooting namespace problems in XPath: the wildcard operator (*),22 which can select all nodes regardless of their namespace. For now, just know that XML namespaces are important in authoring, querying, and sharing your XML documents, particularly in digital humanities projects.

## 3.4.2 Escaping Strings

Another potential source of trouble arises from the use of reserved characters in XML. The rules for reserved characters in XML are pretty simple, actually. You cannot use an ampersand (&) or a left angle bracket (<) unless you escape them, that is, substitute &amp; for an ampersand and &lt; for the left angle bracket. These character entities are built into the XML recommendation and you can use them without declaring them.

Sounds easy, right? In general, it is. However, problems could arise when you're writing an XQuery application for the web. Let's say you're designing an application that will send an HTML page to end users. As with most web pages these days, you want that HTML page to provide a user with an interactive experience. So you include some JavaScript code like the following.

```javascript
<script>
evaluateCondition() && alert("Condition is true!")
</script>
```

Without delving into what this JavaScript does, we can already see a problem. The ampersands in the JavaScript (&&) will cause our XML parser to complain. We have to rewrite the statement like this:

```javascript
<script>
evaluateCondition() &amp;&amp; alert ("Condition is
true!")
</script>
```

However, now we have another problem. Our XML parses, but our JavaScript might not work. If your XQuery parser does not serialize the ampersands properly, the JavaScript engine will encounter &amp;&amp;, complain, and fail to run the script in the user's browser. To get around this problem, we can use a CDATA section. The syntax for introducing a CDATA section is <![CDATA[ as an opening tag and ]]> as a closing tag.

```javascript
<script>
<![CDATA[ evaluateCondition() && alert ("Condition is
true!" )]>
</script>
```

CDATA stands for “Character Data,” in contrast to PCDATA, or “Parsed Character Data.” As the distinction suggests, CDATA is not parsed by the XML processor. So character entities in your XML won’t be expanded, and normally illegal characters like < and & won’t trip up the XML processor.

XQuery 3.1 has added one more way to build strings without worrying about escaping special characters. This new method of creating strings, called *string constructors*, is a welcome addition, particularly if you make extensive use of JavaScript or other formats that employ these special characters in your XQuery. We'll cover string constructors in chapter seven.

## 3.4.3 Whitespace

A third potential “gotcha” for XML authors has to do with *whitespace*—the spaces, tabs, returns, and so on in your XML documents. XML parsers generally do a good job at distinguishing between *significant* and *insignificant* whitespace. First, let’s define whitespace in XML. According to the XML 1.0 recommendation, *whitespace* “consists of one or more space characters ..., carriage returns, line feeds, or tabs.”23 These whitespace characters are significant when they contribute to the meaning of the encoded information. They are not significant when they only contribute to the appearance of an XML document. If that seems a little abstract, let’s take a look at an example. Take this XML document:

```
<text><p>Hello!</p> <p>I am an XML Document.</p></text>
```

The whitespace inside the second <p> element is significant. If you changed I am an XML Document. to read IamanXMLDocument., you have changed its meaning, so the whitespace between these words is significant. But the space between the two <p> elements exists only for readability, so it is not significant. In fact, it might be better to render that same document this way:

```
<text>
<p>Hello!</p>
<p>I am an XML Document.</p>
</text>
```

In theory, you can use the `xml:space` attribute to control this behavior. The assumed value of this attribute is *default*. However, if you want to preserve the space between the two paragraphs, rather than separate the nodes with carriage returns and indentations, you can change its value to preserve. In this case, the space between the two <p> elements will remain.

```
<text xml:space="preserve"><p>Hello!</p> <p>I am an XML Document.</p></text>
```

Why did we provide the caveat, “in theory,” above? Because when processing XML with XQuery, we have to consider not only XML’s rules for whitespace, but also the rules for handling whitespace in XQuery, as well your particular XQuery processor’s implementation of these rules. This complexity can lead to confusing and unexpected results. For example, an XQuery processor might well take the example above and ignore the whitespace between the two <p> elements, despite the xml:space=“preserve” attribute!

```
<text xml:space="preserve"><p>Hello!</p><p>I am an XML Document.</p></text>
```

XQuery’s rules for the treatment of whitespace in this element are enumerated in section 3.9.1.4, “Boundary Whitespace,” of the XQuery Recommendation.24 To preserve the whitespace exactly as it appeared, you’ll need to direct the XQuery processor to preserve whitespace rather than apply its standard rules for indenting, spacing, and new lines:

```
declare boundary-space preserve;
```

```
<text xml:space="preserve"><p>Hello!</p> <p>I am an XML Document.</p></text>
```

Does this seem complicated? It is—even for us. And these remarks do not exhaust everything that might be said about handling whitespace in XML and XQuery. XQuery implementations with XML databases have their own product-specific settings that control how boundary spaces are handled when documents are ingested into the database. There are also functions in XQuery that normalize the spacing in strings; we’ll discuss these functions further in chapter six. There are also serialization methods and options, which we first mentioned briefly at the end of chapter two, but we'll cover them in more length in chapter twelve. Perhaps the best advice when working with whitespace in XML documents is to be conscious of the handful or so layers that can affect whitespace, and to be explicit rather than to rely on default behaviors.

Note, too, that certain XML vocabularies provide special elements for explicitly encoding whitespace. The TEI Guidelines, for example, provide a mechanism for encoding spaces, gaps, and line breaks. As a result, as the TEI wiki notes, “the xml:space attribute is rarely used. Whatever could be accomplished by setting its value to preserve would be better accomplished by using native TEI elements.”25 Using such vocabulary-specific mechanisms in your data might give you better control over whitespace and relieve you somewhat of the burden of guessing how to handle whitespace in your data when you encounter it in the XQuery you write.

That might seem like a lot of “gotchas.” We don’t mean to put you off using XML or XQuery—all data standards have their idiosyncrasies. XML might seem to some to be more complicated than other data standards, but this is because of the challenges we give XML. Documents are simply more complicated than most data that computers have to deal with. As humanists, we know it isn’t easy to represent narrative information digitally. In an ideal world, perhaps we could iron out the complexities, but the standards bodies that created them in the first place move slowly, and these same complexities often provide expressiveness or flexibility that we might not see or need—at least at first. It is far preferable to tolerate some complexity than to sacrifice the richness of our abilities to represent humanities data. Such is the life of the digital humanist, so let’s keep going!

## 3.5 Questions and Exercises

Use the following questions to review your grasp of the material, or for discussion with your classmates:

- 1. What were the goals behind the creation of XML? In particular, how did it improve on its predecessors, and what does it offer in contrast to closed, binary formats that make it an attractive format for digital humanities data?
