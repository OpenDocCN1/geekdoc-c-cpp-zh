
- 2. What rules must a well-formed XML document conform to?

- 3. In <person type="president" />, what is the name of the element, and what is the name of the attribute? Is president the value of the element or the attribute?

- 4. What is wrong about this? <person>Barack Obama</person type="president" />.

- 5. What is wrong about this? <<x><y></x></y>

- 6. What are the five types of XML nodes?

- 7. What are the tree and genealogy metaphors we used to describe XML's structure?

- 8. What is the difference between well-formedness and validity in terms of an XML document?

- 9. What are the four XML schema languages? If your project or community uses an XML vocabulary, find out what schema languages are used to ensure documents are valid.

- 10. What is the significance of the XML Information Set and the XQuery and XPath Data Model to XQuery?

- 11. What are XML namespaces for? What namespaces does your project or community use? In the following element, which part is the namespace prefix, and which part is the namespace URI? What is this element's local name? <tei:TEI xmlns:tei="http://www.tei-c.org/ns/1.0">

- 12. What are the two ways covered in this chapter to escape an ampersand?

- 13. What kinds of characters make up whitespace? What is the defining difference between significant and insignificant whitespace? Does your project or your community's XML encoding guidelines prescribe how to approach whitespace?

### Try these exercises to expand your grasp of the material:

- 1. Enter the following XML element into your XQuery editor. Add spaces and returns between the elements and the attributes, and within the text nodes and attribute values. Run the query after each change, and observe which of your changes to the XML document are reflected in the output. What factors about XML whitespace rules account for the changes you see or do not see?

```
<opener xmlns="http://www.tei-c.org/ns/1.0">
<salute>Dear</salute>
<roleName type="honorific">Mr.</roleName>
<persName reg="Obama, Barack"
role="president">Obama</persName>, </opener>
```

- 2. Now enter this as the first line of your query, on the line above the <opener> element:

```
declare boundary-space preserve;
```

How does this change the behavior of your query? Change preserve to strip, and observe what changes. Which of these values is the default value for your XQuery implementation? (You can figure this out by trying the query with and without the declaration. If a declaration doesn't change the results, it's the default.)

- 3. Test your knowledge of the types of XML nodes by naming the node types in the <opener> document above. Add a comment and a processing instruction. Experiment with how adding whitespace within and around these nodes affects the results of your query.

## CHAPTER 4

## Finding Your Way Around with XPath

Have you had enough of preliminaries? Good! We're moving forward in this chapter to explore the XML Path Language, or XPath. As you'll discover, XPath can be actually hard to distinguish from XQuery because XPath makes up such a substantial portion of XQuery. We are not going to worry too much about where XPath leaves off and XQuery begins in this chapter. Our goal here is just to teach you the basics. We'll explore more powerful features of XPath as we move along in this book.

A note for the more experienced: If you've only used XPath 1.0 in the past, the expanded features of XPath covered here might be surprising. In comparison with XPath 1.0, XPath 3.1 contains many features—for example, the ability to write functions—that you might associate with XQuery or XSLT. In fact, XQuery could be considered just an extension of XPath. As the specification reads, "In general, any expression that is syntactically valid and executes successfully in both XPath 3.1 and XQuery 3.1 will return the same result in both languages." So we could say that we're starting to learn XQuery in this chapter. But we'll try to keep things simple in this chapter. Just don't be perplexed if some surprising features pop up from time to time.

So what is XPath? Basically, XPath provides a way to navigate around XML documents. We've already seen that it's possible to look at XML from different perspectives—as markup language describing a document and as an abstract language describing a data structure. All well-formed XML documents exhibit a tree structure—a single root element that can contain child elements and other kinds of nodes. Since XML documents have a predictable structure, we can use a limited set of expressions to explore them. XPath provides that language.

To begin exploring XPath, let’s examine a simple XML document containing the salient details about a recent book:

```
<book>
<title>Primo Levi: The Matter of a Life</title>
<author>Berel Lang</author>
<date year="2013">November 26, 2013</date>
<publisher>
<city>New Haven</city>
<press>Yale University Press</press>
</publisher>
<identifier type="ISBN-10">0300137230</identifier>
<identifier type="ISBN-13">978-0300137231</identifier>
</book>
```

Since this document is well-formed XML, we can use XPath to look up specific items of information from its contents. Let’s start by learning how to navigate XPath axes.

> Note: To follow along with the examples in this section, we recommend that you use an XML editor like oXygen that has an XPath toolbar that allows you to explore a document with XPath. You’ll definitely learn more quickly if you copy the XML document above into the editor and try out these XPath exercises yourself in the XPath toolbar. If you don’t have oXygen, we can achieve the same goal by pasting the following “skeleton” XPath into your editor and following the directions.

Note that the directions are inside XQuery comments, which are a pair of smiley faces: (: This is a comment in XQuery! :). We’ll use this skeleton while ignoring the syntax of the XQuery until we get to the next chapter:

```
xquery version "3.1";
declare context item := document {
(: Place your XML document on the following line :)
};
(: Enter your XPath expression on the following line :)
```

### 4.1 XPath Axes

To look up the author of the book, we will start from the root element <book> and look for the <author> element inside it. How do we describe the relationship between the <book> and <author> elements? In XPath terms, <title> is a child of <book>, or, more precisely, <title> can be found by traversing the <book> element's child axis. Think of an axis as a direction, or dimension, that we travel along to get to different parts of an XML document. XPath gives us a language for navigating the structures of an XML document using these axes. There are actually thirteen discrete axes in XPath (see the diagram above), but for now we will focus on the child axis. Can we write an XPath expression that takes us along the child axis to the <title> element? Here is that expression, using XPath's verbose unabbreviated syntax, which spells out the name of the axes:

```
/child::book/child::title
```

Let's look at the parts of this XPath expression carefully, from left to right. First, note that the expression begins with a slash (/) character, known in XPath as the path operator. In the context of the XML document open in our editor, an XPath expression starting with a slash selects the document's document node. A document node is the implicit, conceptual wrapper around all XML documents, according to the XML Data Model (XDM). From this perspective, the first element we see in the document, the root element, <book>, is actually inside, or rather, a child, of the document node.

To select the root element, <book>, we proceed from the document node along the child axis, with child::book. This is an XPath axis step. In XPath's unabbreviated syntax, an axis step is expressed as an axis name (in our case, the child axis), a double colon (::), and a node test (in our case, an element named book). A node test is a way to select elements, attributes, or other kinds of XML nodes by their name and, as we will learn in the next section, by their type. After the child::book axis step, another axis step appears, preceded by a slash:

/child::title. This slash separates the two axis steps, and child::title takes us along the child axis to the <title> element.

Try running this XPath expression on the <book> element in your editor. The result should be this:

```
<title>Primo Levi: The Matter of a Life</title>
```

Congratulations! You have written a simple XPath expression to look up the book's title.

### 4.2 Node Tests by Kind

Notice that the XPath expression above produced an element. What if we only wanted the words inside the <title></title> tags, or, in other words, the child text node of the <title> element? But text nodes don't have a name like an element does. How do we select a node without a name? Node tests allow us to select nodes not only by their name but also by their kind. The node test for selecting text nodes is text(). Let's select the <title> element's child text node:

```
/child::book/child::title/child::text()
```

This expression returns just the text node: Primo Levi: The Matter of a Life.

XPath provides us with ways to select all types of XML nodes. As with other complex parts of XQuery, we'll introduce the most common node tests here in the book and use footnotes to point you to where you can find the full list. The most common node tests are
