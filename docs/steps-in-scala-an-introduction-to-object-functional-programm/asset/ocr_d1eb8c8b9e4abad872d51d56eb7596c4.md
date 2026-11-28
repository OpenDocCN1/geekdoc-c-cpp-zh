```
import scala.xml.dtd.*
val doctype = DocType("svg",
  PublicID("-//W3C//DTD SVG 1.1//EN",
    "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"),
  Nil)
```

It is now possible to use the saveFull method:

```
XML.saveFull("circle.svg", z, "UTF-8", true, doctype)
```

The third argument is the encoding of the output file and the fourth a boolean value that controls whether an XML declaration will be printed or not. In particular, if it evaluates to true, then the XML declaration is included. Method write takes the same arguments as method saveFull, except that the first argument must be a java.io.Writer (see previous section).

# 5.5 XML searching à la Scala

Scala provides methods and operators that mimic the capabilities provided by languages like XPath and XQuery. XPath is a language that can be used to navigate through elements and attributes in an XML document. XQuery is an extension of XPath version 2.0 and operates on the logical structure of an XML document. Scala's XML library defines two projection functions that are similar to XPath axes, that is, a path through the XML structure that makes use of particular relationship between nodes. In order to make clear what this means, let us start with a simple Scala command:

```
poem(i) =
<poem>
<title subtitle="In the Dark">Magic Everywhere</title>
<poet>Yannis Papadopoulos </poet>
<year>1942</year>
<stanza>
<verse> There's magic everywhere </verse>
<verse> When I see your blue eyes </verse>
</stanza>
</poem>
```

Assume that one needs to create a new object (for example, an array of objects) that will contain the name of each poet and the title of each poem (in this section we will concern ourselves only with the extraction of the data). The first thing we need to do is to extract the nodes that contain the relevant data. The operators \\ and \\ can be used to extract nodes from XML content. In particular, an expression of