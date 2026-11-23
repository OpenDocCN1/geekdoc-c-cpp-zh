In the same way, the Textbox element and its three nested elements are written, as shown in Listing 5.14.

# LISTING 5.14: Writing Three of the TextBox Control's Properties to the XML File

```
// Begin the Textbox element,
// write the three data elements (ScrollBars,
// WordWrap, TextAlign), and
// end the Textbox element.
xmlWrtFontInfo.WrItStartElement(strTextbox);
xmlWrtFontInfo.WrItElementString(
    strScrollBars,
    XmlConvert.ToString(
        unchecked((int)textThis.ScrollBars)));
xmlWrtFontInfo.WrItElementString(
    strTextAlign,
    XmlConvert.ToString(
        unchecked((int)textThis.TextAlign)));
xmlWrtFontInfo.WrItElementString(
    strWordWrap,
    XmlConvert.ToString(textThis.WordWrap));
xmlWrtFontInfo.WrItEndElement();
```

Finally, the NotepadCE element's closing tag is written, the buffer is flushed, and the file is closed:

```
// End the root element, end the document,
// and flush and close the file.
xmlWrtFontInfo.WrItEndElement();
xmlWrtFontInfo.WrItEndDocument();
xmlWrtFontInfo.Flush();
xmlWrtFontInfo.Close();
}
```

The read routine used to restore the file is similar in the way that it opens and closes the file, but it is different in the way that it processes the file—it uses a read loop and extracts the nodes it is interested in as they are retrieved.

Listing 5.15 shows the opening code.

# LISTING 5.15: The Start of the Routine For Reading Values from the XML File

```
public void ReadFromFile(
    string strDirName,
    string strXMLFileName,
    Encoding encodingFile
    )
{
    // Temp fields to hold values as they are read
```