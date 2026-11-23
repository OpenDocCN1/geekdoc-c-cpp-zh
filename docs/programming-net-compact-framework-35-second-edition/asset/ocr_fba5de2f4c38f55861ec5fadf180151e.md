# 5.2.11 XML File I/O

Another option for saving settings is to save them in an XML file. XML is a text-based format for the exchange of information, standardized by the World Wide Web Consortium. Although XML requires a large number of bytes for the amount of data it carries, its text-based format makes it readable by both people and machines, and its standardization makes it portable across a variety of platforms. For small amounts of data, such as our font settings, it is an excellent format.

XML stores data within elements, which can be nested within other elements, as shown in the XML text listed here:

```
<?xml version="1.0" encoding="us-ascii"?>
<NotepadCe>
<Font>
<Name>Microsoft Sans Serif</Name>
<Size>8.25</Size>
<Style>0</Style>
</Font>
<Textbox>
<ScrollBars>0</ScrollBars>
<TextAlign>0</TextAlign>
<WordWrap>true</WordWrap>
</Textbox>
</NotepadCe>
```

An element can contain values, such as Microsoft Sans Serif and 8. 25, either in the body of the element or in its attributes. In our application, we avoid the use of attributes and keep things simple by writing our settings values to element data rather than as attribute values.

To read and write XML we use an XmlTextReader object and an XmlTextWriter object. The XmlTextReader object uses a TextReader object to do the actual I/O (and similarly for the XmlTextWriter) while providing us with XML-specific functionality, such as writing the opening tag of an element or setting the number of spaces to be used for indentation.

As we did with binary I/O, we define a structure to hold the necessary settings and give it the ability to read from and write to a file by coding a read method and a write method within the structure itself. The structure will group the settings into two categories: those that are font settings and those that are settings of the multiline TextBox control, as shown in the previous XML code.

We begin by defining the element names and a field to hold a reference to the multiline TextBox control. Because we are saving the settings of this