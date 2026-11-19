
Figure 14.5 shows a screenshot of the running application.

![](img/12fdd2321a174fc4308428425c32fe0d_484_0.png)

FIGURE 14.5 Palindrome Checker

## 14.6 Exercises: Validation and Regular Expressions

- 1. Design an Address Form like that shown in Figure 14.6.

![](img/12fdd2321a174fc4308428425c32fe0d_484_1.png)

FIGURE 14.6 Address Form

When the user selects a country from the combo box, the program must set an appropriate validator on the stateEdit, zipEdit, and phoneEdit QLineEdit widgets. Also, the dialog labels should change in the following ways:

- a. USA:
  - Set the zipLabel to Zip.
  - Set the stateLabel to State.

- b. Canada:
  - Set the zipLabel to Postal Code.
  - Set the stateLabel to Province.
- c. Add another country of your choice with appropriate validators.

Make sure that invalid inputs are never accepted (disable the OK button, too). When the user clicks Ok, close the dialog and print out the value of each field. You can start with handout/validation/addressform.ui if you like.

- 2. International Standard Book Number (ISBN) is a coding system for books and other publications. ISBNs come in different sizes (10-digit and 13-digit), and they break down into substrings that identify language group, publisher, and title. In addition, the rightmost digit is a check digit that is computed from the other digits for error detection.

Assume that the ISBN-10 code (including the check digit) looks like this:

```
d1d2d3 ... d9d10
```

Then the following equation must balance:

```
(10*d1 + 9*d2 + 8*d3 + ... + 2*d9 + d10) % 11 = 0
```

If the required value for the check digit is 10, use the letter X in that position. Define a qValidator that accepts an ISBN-10 code if and only if it has a correct check digit. You can test it with 0-306-40615-2 (valid) and 0-306-40615-5 (invalid).

- 3. Find out (e.g., from the Wikipedia article) how to validate the check digit for an ISBN-13 code and define a qValidator that accepts one if and only if its check digit is correct.

- 4. Can you make a single qValidator that can handle both ISBN-10 and ISBN-13 codes (validating only the check digit)?

1 There is an interesting article in Wikipedia [http://en.wikipedia.org/wiki/ISBN] that explains the system. http://en.wikipedia.org/wiki/ISBN

## 14.7 Review Questions

- 1. What is an input mask? What can an input mask do for you?

- 2. What is a regular expression? What can you use it for?

- 3. What is a validator? What is it used for?

- 4. Describe three different kinds of validators.

- 5. What is a regular expression meta-character? There are four kinds of meta-characters: quantifier, character set, group, and anchor. Give examples of each type and explain what they mean.

- 6. Why would you want to extend qValidator?

## Parsing XML

This chapter demonstrates three different ways to parse XML data: two available from Qt's XML module, and a new, improved one from Qt's core module. These examples show parse-event-driven parsing with SAX (the Simple API for XML), tree-style parsing with DOM (the Document Object Model), and stream-style parsing with QXmlStreamReader.

XML is an acronym for Extensible Markup Language. It is a markup language similar to HTML (Hypertext Markup Language), but with stricter syntax and no semantics (i.e., no meanings associated with the tags).

XML's stricter syntax is in strong contrast to HTML. For example:

- Each XML `<tag>` must have a closing `</tag>`, or be self-closing, like this: `<br />`.
- XML tags are case-sensitive: `<tag>` is not the same as `<Tag>`
- In an XML document, the characters `>` and `<` that are not actually part of a tag must be replaced by their passive equivalents `&gt;` and `&lt;`, to avoid confusing the parser.
- In addition, the ampersand character (`&`) must be replaced by its passive equivalent, `&amp;`, for the same reason.

Example 15.1 is an HTML document that does not conform to XML rules.

### EXAMPLE 15.1 src/xml/html/testhtml.html

```
<html>
<head> <title> This is a title </title>

<!--- Unterminated <link> and <input> tags are commonplace
in HTML code: -->
<link rel="Saved&amp;Searches" title="oopdocbook"
href="buglist.cgi?cmdtype=runnamed&amp;name=cmdcmd-oopdocbook">
<link rel="Saved&amp;amp;Searches" title="queryj"
href="buglist.cgi?cmdtype=runnamed&amp;name=cmdcmd-queryj">
</head>
<body>
<p> This is a paragraph. What do you think of that?
HTML makes use of unterminated line breaks: <br>
And those do not make XML parsers happy. <br>

<ul>
<li> HTML is not very strict.
<li> An unclosed tag doesn't bother HTML parsers one bit.
</ul>

</body>
</html>
```

If we combined XML syntax with HTML element semantics, we would get a language called XHTML. Example 15.2 shows Example 15.1 rewritten as XHTML.

### EXAMPLE 15.2 src/xml/html/testxhtml.html

```
<!DOCTYPE xhtml >
<html>
<head>
<title> This is a title </title>
<!-- These links are now self-terminated: -->
<link rel="Saved&amp;amp;Searches" title="oopdocbook"
href="buglist.cgi?cmdtype=runnamed" />
<link rel="Saved&amp;amp;Searches" title="queryj"
href="buglist.cgi?namedcmd=queryj" />
</head>
<body>
<p> This is a paragraph. What do you think of that? </p>
```

```
<p>
Html self-terminating line breaks are ok: <br/>
They don't confuse the XML parser. <br/>
</p>

<ul>
<li> This is proper list item </li>
<li> This is another list item </li>
</ul>
</body>
</html>
```

XML is a whole class of file formats that is understandable and editable by humans and by programs. XML has become a popular format for storing and exchanging data from Web applications. It is also a natural language for representing hierarchical (tree-like) information, which includes most documentation.

Many applications (e.g., Qt Designer, Umbrello, Dia) use an XML file format for storing data. Qt Designer .ui files use XML to describe the layout of Qt widgets in a graphical user interface (GUI). This book is written in a flavor of XML called Slacker's DocBook.1 It's like DocBook,2 an XML language for writing books, but it adds some shorthand tags from XHTML and custom tags for describing courseware.

An XML document consists of nodes. Elements are nodes and look like this: <tag>text of elements </tag>. An opening tag can contain attributes. An attribute has the name="value". Elements nested inside one another form a parent-child tree structure.

### EXAMPLE 15.3 src/xml/sax/samplefile.xml

```
<section id="xmlintro">
<title> Intro to XML </title>
<para> This is a paragraph </para>
<ul>
<li> This is an unordered list item. </li>
<li c="textbook"> This only shows up in the textbook </li>
</ul>
<p> Look at this example code below: </p>
<include src="xmlsamplecode.cpp" mode="cpp"/>
</section>
```

[1] http://slackdoc.tigris.org
[2] http://www.docbook.org

In Example 15.3, the `<ul>` has two `<li>` children, and its parent is a `<section>`. Elements with no children can be self-terminated with a `/`, e.g., `<include/>`. Some elements, such as `<section>` and `<include>`, have attributes. Most parsers ignore extra whitespace, but indenting nested elements makes the code more readable by humans.

### QUESTION

![](img/12fdd2321a174fc4308428425c32fe0d_490_0.png)

How many direct children are there of the `<section>`?

## XML Editors

There are several open source XML editors available. We encourage you to try them before you invest in a commercial solution.

- 1. jEdit™ has an XML plugin that works quite well. (Be sure to enable Sidekick).
- 2. For KDE users, there is quantra. Like Kdevelop, this is based on kate, the KDE advanced text editor. If you are accustomed to using emacs keys, be sure to get this Kate plugin: ktexteditor-emacsextensions.

### TIP

The free tool xmllint is handy for checking an XML file for errors. It reports descriptive error messages (mismatched start/end tags, missing characters, and so on) and points out where the errors are. It can be used to indent, or “pretty print,” a well-formed XML document. It can also be used to join multipart documents that use XInclude or external entity references—two features that are not supported by the Qt XML parsers.

## 15.1 The Qt XML Parsers

XML is widely used as a medium of exchange between programs and as a convenient way to store and transmit hierarchical data. This implies that, for each program that produces XML output, there must be a corresponding program that reads it and produces something meaningful from it. For example: converting the `.xmi` file produced by Umbrello to a graphic diagram, converting the `.ui` file produced by Designer to a

1 http://www.jedit.org
2 http://quantra.kdewebdev.org/
3 http://www.kde-apps.org/content/show.php?content=21706
