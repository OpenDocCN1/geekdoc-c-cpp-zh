# # Parsing XML

This chapter demonstrates three different ways to parse XML data: two available from Qt's XML module, and a new, improved one from Qt's core module. These examples show parse-event-driven parsing with SAX (the Simple API for XML), tree-style parsing with DOM (the Document Object Model), and stream-style parsing with QXmlStreamReader.

XML is an acronym for Extensible Markup Language. It is a markup language similar to HTML (Hypertext Markup Language), but with stricter syntax and no semantics (i.e., no meanings associated with the tags).

XML's stricter syntax is in strong contrast to HTML. For example:

+   - Each XML `<tag>` must have a closing `</tag>`, or be self-closing, like this: `<br />`.
+   - XML tags are case-sensitive: `<tag>` is not the same as `<Tag>`
+   - In an XML document, the characters `>` and `<` that are not actually part of a tag must be replaced by their passive equivalents `&gt;` and `&lt;`, to avoid confusing the parser.
+   - In addition, the ampersand character (`&`) must be replaced by its passive equivalent, `&amp;`, for the same reason.