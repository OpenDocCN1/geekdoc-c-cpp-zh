+   Microsoft Tafiti as a beta
+   ResHarper on Visual Studio
+   Microsoft Data Platform for Performance and Reliability Issues
+   First Review of the Professional XML
+   Go to MIX07 for free!
+   Microsoft Surface and the Future of Home Computing?
+   Alas my friends-I'm "not" TechEd bound

# MORE QUERY TECHNIQUES FOR XML DOCUMENTS

If you have been working with the XML document hamlet.xml, you will notice that it is quite large. So far, you've seen a couple of ways to query into the XML document in this chapter; this section takes a look at reading and writing to the XML document.

# Reading from an XML Document

Earlier you saw just how easy it is to query into an XML document using the LINQ query statements, as shown here:

```
var query = from people in xdoc.Descendants("PERSONA")
select people.Value;
```

This query returns all the players found in the document. Using the Element method of the XDocument object, you can also access specific values of the XML document that you are working with. For instance, the following XML fragment shows you how the title is represented in the hamlet.xml document:

```
<?xml version="1.0"?>
<PLAY>
<TITLE>The Tragedy of Hamlet, Prince of Denmark</TITLE>
<!-- XML removed for clarity-->
</PLAY>
```

As you can see, the <TITLE> element is a nested element of the <PLAY> element. You can easily get the title by using the following bit of code in your console application:

```
XDocument xdoc = XDocument.Load(@"C:\hamlet.xml");
Console.WriteLine(xdoc.Element("PLAY").Element("TITLE").Value);
```

This bit of code will output the title, The Tragedy of Hamlet, Prince of Denmark, to the console screen. In the code, you were able to work down the hierarchy of the XML document by using two Element method calls—first calling the <PLAY> element and then the <TITLE> element found nested within the <PLAY> element.

Looking again at the hamlet.xml document, you will see a large list of players who are defined with the use of the <PERSONA> element:

```
<?xml version="1.0"?>
<PLAY>
<TITLE>The Tragedy of Hamlet, Prince of Denmark</TITLE>
<!-- XML removed for clarity-->
<PERSONA>
```