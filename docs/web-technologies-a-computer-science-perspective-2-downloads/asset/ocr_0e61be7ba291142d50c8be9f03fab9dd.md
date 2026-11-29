space characters (tabs, newlines, and carriage returns) are converted to space characters, and consecutive space characters are collapsed to a single space. So if `normalize-space()` is called on the string returned by the preceding example, the result will be `1 2 3`.

If the `id()` function is called with a string of white-space-separated identifiers, a list of nodes having `id` attributes with these identifiers as their values is returned. For example, `id("node4 para10")` returns the two nodes with `id` values node4 and para10, if there are any such nodes.

# ## 7.9 Template-based Transformation: XSLT

At this point, you should have a reasonable understanding of many features of XPath. We're now ready to turn to XSLT.

# ### 7.9.1 "Hello World!" Revisited

Let's begin our study of XSLT by looking more closely at the example XSLT document of Figure 7.12. First, the root element of an XSLT document can be named either `transform`, as shown in this example, or `stylesheet`. There is no semantic difference between these elements, but I suggest using `transform` for XSLT documents that do not generate XSL-FO markup, and `stylesheet` for those that do. I will therefore use `transform` as the root element in all of my XSLT examples. The version attribute of the root element is required. For the version of XSLT described in [W3C-XSLT-1.0], which is the reference for material in this section, 1.0 must be specified as the value of the version attribute.

By convention, the XSLT namespace `http://www.w3.org/1999/XSL/Transform` is normally associated with the namespace prefix `xsl`, as illustrated in Figure 7.12. Also, when XSLT is used for general-purpose transformation from one XML application to another, the default namespace for the XSLT document is normally set to that of the target application. In this example, since the goal is to generate an XHTML document, the XHTML namespace is specified as the default namespace for the XSLT document.

The content of the root element often consists of one or more `template` elements; there is just one such element in the example. Each template represents a `template rule`, which typically consists of two parts: an XPath expression specified as the value of the `template` element's `match` attribute and known as the template rule's `pattern`; and the content of the template rule, which is known as the `template portion` of the rule.

Software for performing an XSLT transformation, such as JAXP, is known as an `XSLT processor`. Recall that an XSLT processor is given two inputs—an XSLT document and a source XML document—and produces a single result XML document. Internally, an XSLT processor represents each of these documents as an XPath tree, called the `source tree`, the `style-sheet tree`, and the `result tree`, respectively. Since all three trees are XPath trees, nodes in any of these trees (or more generally, lists of nodes) can be referenced using XPath expressions.

One other thing to note about the trees built by an XPath processor is that, by default, any text node in either the source tree or style sheet tree that contains only white space is removed from the tree (one exception is white space contained in an `xsl:text` element of an XSLT document; this element is discussed later). For the most part, this means that white