TextBox control's font, not the form's font, we do not need a separate variable for the font. We provide an overloaded constructor so that the reference to the multiline TextBox control can be specified as the structure is created. Listing 5.11 shows the code.

# LISTING 5.11: The Start of the Structure for Saving Settings

```
public struct OurFormInfoXML
{
    // Field names
    private const string strNotepadCE = "NotepadCe";
    private const string strFont = "Font";
    private const string strName = "Name";
    private const string strSize = "Size";
    private const string strStyle = "Style";
    private const string strTextbox = "TextBox";
    private const string strScrollBars = "ScrollBars";
    private const string strTextAlign = "TextAlign";
    private const string strWordWrap = "WordWrap";

    // The TextBox whose settings are to be saved
    private TextBox textThis;

    // Constructor
    public ourFormInfoXML(TextBox textThis)
    {
        // Store reference to the TextBox.
        this.textThis = textThis;
    }
}
```

The routine to save the settings creates an XmlTextWriter object and sets it for an indentation of size three spaces, as shown in Listing 5.12.

# LISTING 5.12: The Start of the Structure's Routine for Saving Settings

```
public void WriteToFile(
    string strDirName,
    string strXMLFileName,
    Encoding encodeFile)
{
    // Ensure the directory and file exist.
    if ( ! Directory.Exists(strDirName) )
    {
        Directory.CreateDirectory(strDirName);
    }
}
```