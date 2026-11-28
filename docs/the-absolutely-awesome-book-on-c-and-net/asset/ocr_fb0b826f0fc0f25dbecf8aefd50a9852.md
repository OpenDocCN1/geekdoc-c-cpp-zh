# LINQ to XML.

XML documents must still be loaded in memory when they are queried, but they are not modelled with standard collection classes. Instead, a root XDocument class is used to represent an XML document. Usually the XML document will be read from a file or parsed from an XML string:

```
var xmlDoc = XDocument.Parse(xmlString);
```

The Root property will contain an instance of XElement, corresponding to the root element of the XML document. This class provides many methods for accessing the other elements and attributes in the document. The most commonly used among them are probably:

+   - Elements, returning the direct child elements as an instance of IEnumerable<XElement>

+   - Descendants, returning direct and indirect child elements as an instance of IEnumerable<XElement>

+   - Attributes, returning the attributes of the element as an instance of IEnumerable<Attribute>

Since they all return IEnumerable<T>, they can easily be queried using LINQ. They don't provide strong type checking for element and argument names, though. Strings are used instead:

```
var elements = xmlDoc.Root.Elements()
.where(element => int.Parse(element.Attribute("age").Value) >
21);
```

For a certain structure of the XML, the above query would return all person elements with the age attribute above a specific value. Here's an example of such a document:

```
<persons>
<person name="John" surname="Doe" age="33" />
<person name="Jane" surname="Doe" age="42" />
<person name="Johnny" surname="Doe" age="13" />
</persons>
```