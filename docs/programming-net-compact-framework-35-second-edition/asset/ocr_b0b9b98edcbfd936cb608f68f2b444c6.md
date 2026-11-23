```
string tempName = string.Empty;
float tempSize = 0.0F;
int TempStyle = 0;
bool tempWordWrap = false;
int tempScrollbars = 0;
int tempTextAlign = 0;

// Set the current directory.
Directory.SetCurrentDirectory(strDirName);

// Create the XmlTextReader.
XmlTextReader xmLrdrFontInfo = new XmlTextReader(strXMLFileName);
xmLrdrFontInfo.WhitespaceHandling = WhitespaceHandling.None;
```

The routine then uses the MoveToContent method to step over any element(s) at the start of the file that do not contain data. The MoveToContent method can be used as any time in the processing of an XML file. It will bypass elements such as comments and processing instructions (elements that often appear at the start of an XML file).

```
// Skip over nondata stuff at start of file.
xmLrdrFontInfo.MoveToContent();
```

The main processing loop reads each element, checking the element name to see whether it is one we are interested in. More correctly, the loop reads each node. Thus, after the routine has read the value from the Style element, the file is positioned at the closing tag of the Font element. The next read will position the file at the opening tag of the Textbox element, and the read after that will position it at the opening tag of the ScrollBars element, where ReadElementString can be used to extract the value. This loop is shown in Listing 5.16.

One advantage of using XML over binary file I/O is that we can alter the sequence in which we write the settings values without needing to recode our read routine.

# LISTING 5.16: The Main Processing Loop for Reading Values from the XML File

```
// Read each node, looking for the data. If it
// is a node we are interested in, read
// the value.
// Note: ReadElementString will move to the
// next node when done. Do NOT call
// ReadElementString and Read, or you will
```