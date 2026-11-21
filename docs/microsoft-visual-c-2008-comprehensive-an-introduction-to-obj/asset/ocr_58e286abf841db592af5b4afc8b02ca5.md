with <?xml version and ends with ?>. The actual attribute, "1.0", appears in quotes. If you declare a version attribute, it must be the first line in the XML document.

```
<?xml version = "1.0"?>
<!--- This is the employee description -->
<employee>
<name>
<lastName>Beaumont</lastName>
<firstName>James</firstName>
<middleInitial>M</middleInitial>
</name>
<address>
<street>12 Pine Court</street>
<city>Wild Rose</city>
<zip>54984</zip>
</address>
<hourlyPay>21.25</hourlyPay>
</employee>
<!---End of employee XML document -->
```

Figure 17-4 A more detailed employee XML document

> **20 NOTE** The file in Figure 17-4 is on your Student Disk as employee2.xml.

You can place comments anywhere within an XML document. Comments must begin with a left angle bracket, an exclamation point, and two dashes (<!---), and they must end with two dashes and a right angle bracket (--->). You can place any text you want within a comment, except two adjoining dashes. The second line in Figure 17-4 is a comment, as is the last line in the figure.

XML documents can contain any number of nesting levels for their elements. You are not required to indent the elements that are contained within others, as shown in Figure 17-4. If you provide no indentation, it is created for you when you open the document in Internet Explorer, and the collapsible nodes are created in the correct places. Although not required, appropriate indentation makes your document easier to understand. Of course, this is another concept you already appreciate after having written C# programs.

# TWO TRUTHS AND A LIE: UNDERSTANDING XML

+   1. XML is considered to be extensible because it was extended from HTML.
+   2. XML documents contain data and elements that specify the document's structure; XML documents delimit their elements with tags.
+   3. When you create an XML document, you store it in it a file with an .xml extension; you can view an XML document in almost any text editor or Web browser.

The false statement is #1. XML is considered to be extensible because users can extend it by defining their own language elements.