of type UtilRegistry and define a set of strings that we use for the registry key name and the various registry values, as shown in Listing 5.18.

# LISTING 5.18: Declarations for Registry Access

```
// Variables for registry access
UtilRegistry uRegPad = new UtilRegistry();

string strNotepadCE = "NotepadCe";
string strFont = "Font";
string strName = "Name";
string strSize = "Size";
string strStyle = "Style";
string strOptions = "Options";
string strMenu = "Menu";
string strToolBar = "ToolBar";
string strScrollBars = "ScrollBars";
string strTextAlign = "TextAlign";
string strWordWrap = "WordWrap";
```

The request to save the settings, shown in Listing 5.19, is handled by calling to the various overloaded versions of the SetValue method, once for each registry value we wish to save.

# LISTING 5.19: Saving Settings to the Registry

```
private void mItemSettingsSave_Click(object sender,
    EventArgs e)
{
    // Use the UtilRegistry object to save the
    // font settings.
    //
    // UtilRegistry has three overloads for
    // SetValue: string, integer, and boolean.
    // Font Size and Style are data types that
    // derive from integer; they have to
    // be converted to integer for this call.
    // Font.Style data type, because it has
    // the [Flags] attribute, requires an
    // unchecked conversion.
    uRegPad.SetValue(
    strNotepadCE + "^\" + strFont,
    strName,
    textInput.Font.Name);
    uRegPad.SetValue(
    strNotepadCE + "^\" + strFont,
    strSize,
    Convert.ToInt32(textInput.Font.Size));
    uRegPad.SetValue(
    strNotepadCE + "^\" + strFont,
```