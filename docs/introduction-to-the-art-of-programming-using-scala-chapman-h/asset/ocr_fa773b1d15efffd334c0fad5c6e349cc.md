Elements can be nested inside one another. In our sample file, there is a course element that encloses everything else. There are two student elements inside that. Each of these includes elements for the different grades. Most of these are empty elements, but the assignments are not empty and have contents in them.

Any time there is a start tag, there should be a matching end tag. When elements are nested, they have to be nested properly. That is to say that if element-2 begins inside of element-1, then element-2 must also end before the end of element-1. In addition to other elements, you can place general text inside of elements.

# ## 14.1.3 Attributes

Additional information can be attached to both start tags and empty element tags in the form of ATTRIBUTES. An attribute is a name value pair where the value is in quotes and the two are separated by an equal sign. The example XML is loaded with attributes. In fact, every start or empty element tag in the example has an attribute. It is not required that these tags have an attribute, but it is a good way to associate simple data with a tag. Some of the tags in the example show that you can also have multiple attributes associated with them.

# ## 14.1.4 Content

Between a start tag and an end tag you can not only put other tags, you can put plain text. This text is the contents of the element. In the example XML, the assignment element has text in it that serves as a comment on the grade. The text that you put inside of an element is unformatted and can include anything you want. Unlike the markup part of the XML document, there is no special formatting on content.

# ## 14.1.5 Special Characters

While the content does not have any special formatting, it is still embedded in an XML document. There are certain characters that are special in XML that you can not include directly in the content. For example, if you put a '<' in the content it will be interpreted as the beginning of a tag. For this reason, there is a special syntax that you can use to include symbols in the content of an XML file. This syntax uses the other form of markup that begins with `&` and ends with `;`. There are five standard values defined for XML.

+   * `&amp;` = `&`
+   * `&apos;` = `'`
+   * `&gt;` = `>`
+   * `&lt;` = `<`
+   * `&quot;` = `"`

There are many more defined for other specific markup languages. If you have ever looked at HTML you have probably seen `&nbsp;` used to represent spaces.

# ## 14.1.6 Comments

Just like with code, it is helpful to occasionally put comments in your XML. A comment begins with `'<--'` and ends with `'-->'. You can put whatever text you want between these as long as it does not include the sequence to end the comment.