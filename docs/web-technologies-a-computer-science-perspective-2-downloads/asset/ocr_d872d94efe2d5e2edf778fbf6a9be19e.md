Any document that follows the syntactic rules in the preceding list and that has a single root element is an example of a well-formed XML document. So the “Hello World!” example document at the beginning of this section is a well-formed XML document, while a syntactically correct document with two root elements, such as

```
<root1/>
<root2/>
</root2>
</root1>
```

is not considered well formed.

A Java program that processes an XML document typically has two parts. One part normally calls on an API for an XML parser (called an XML processor in [W3C-XML-1.0]) to convert between the XML document and some internal data format, such as a tree structure. This part of the program is often just a few lines of code. This is one of the reasons for the popularity of XML: it is usually easy to import XML data into and export XML data from a program.

The other part of an XML processing program is the actual application software that processes data represented by the XML document. This part of the program needs to know about the semantics of the XML document: what element types and attribute names is it expected to contain, and what do these element types and attribute names mean? For example, Figure 7.1 is an XML document that represents a so-called RSS feed, a document designed to provide summary information about a Web site (the acronym RSS has been used by different developers to stand for different things; one such phrase, “rich site summary,” is probably as good a description as any of how RSS feeds tend to be used). An application program processing this file needs to be aware that RSS feed documents have element types such as rss, title, link, and so on, and needs to understand what each of these elements represents (we’ll briefly define these later). An XML vocabulary is created by specifying a complete description of the elements and attributes for a specific type of XML document. (An XML vocabulary is also sometimes referred to as an XML application, but I will use the term “application” to refer to software that processes an XML document.) While XHTML is one of the first and also probably the best-known of the many XML vocabularies that have been defined, there are many other XML vocabularies that are also in widespread use. One of these vocabularies, SOAP, is covered in Chapter 9. We’ll also see several examples of special-purpose XML vocabularies in the remaining chapters of this book.

An XML vocabulary can be specified in a variety of ways. Simple XML vocabularies intended to be used by a small group of developers may be specified informally using natural language. Vocabularies intended to be made publicly available are normally specified more formally. For example, the specification for such an vocabulary might include an XML DTD (DTDs were described in detail in Section 2.10) in order to provide an unambiguous definition of the valid contents of element types, the attributes for each element type and their data types, entity definitions, and so on.

If a DTD is available for an XML vocabulary, then an XML document written according to the vocabulary can include a document type declaration in order to associate the document with the appropriate DTD, just as XHTML documents included a document