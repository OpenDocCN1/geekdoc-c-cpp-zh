As long as we're covering the basics of XML, let's also briefly review the five types of XML nodes: elements, attributes, text, comments, and processing instructions. We just covered elements and their variants above. Attributes look like this:

```
<person type="president"/>
```

An attribute can only exist as a child of an element in XML, which explains the presence of the `<person>` element here. The attribute bit, `type="president"`, consists of two parts, a `name` (type) and a `value` (president). In other words, an attribute is a name-value pair, and is always expressed as `name="value"`. Now, let's add a text node to this element:

```
<person type="president" n="44">Barack Obama</person>
```

We've added not only the text node "Barack Obama" but also a second attribute. An element can have many attributes, but they are listed only on the open tag, never on the close tag. To round out our review of the different types of XML nodes, here are the last two, comments and processing instructions:

```
<!-- This is a comment. -->
```

A comment node is simply a string, or a series of characters, encased between `<!--` -- at the start and `-->` at the end. Comments are useful for leaving notes to yourself or others about your XML markup. Comments are rarely displayed when a document is shown outside the text editor, meaning it is not seen in print or in a web browser. You can look up or create comments with XQuery, but more often comments are used when authoring XML. Last, let's look at a processing instruction:

```
<?xml-model href="tei_all.rng" type="application/xml" schematypens="http://purl.oclc.org/dsdl/schematron"?>
```