TextPoint. You should be able to easily apply the concepts here to the text view.
Because EditPoint objects expose the most functionality and play the central role with text editing, we have provided a list of their type members in Table 14.13.

| Property | Description |
| :--- | :--- |
| AbsoluteCharOffset | The number of characters from the start of the document to the current location of the edit point |
| AtEndOfDocument | Boolean flag indicating whether the point is at the end of the document |
| AtEndOfLine | Boolean flag indicating whether the point is at the end of a line in the document |
| AtStartOfDocument | Boolean flag indicating whether the point is at the beginning of the document |
| AtStartOfLine | Boolean flag indicating whether the point is at the start of a line in the document |
| CodeElement | The code element that maps to the edit point's current location |
| DisplayColumn | The column number of the edit point |
| DTE | The root automation DTE object |
| Line | The line number where the point is positioned |
| LineCharOffset | The character offset, within a line, of the edit point |
| LineLength | The length of the line where the edit point is positioned |
| Parent | The parent object of the EditPoint2 object |

| Method | Description |
| :--- | :--- |
| ChangeCase | Changes the case of a range of text |
| CharLeft | Moves the edit point to the left the specified number of characters |
| CharRight | Moves the edit point to the right the specified number of characters |
| ClearBookmark | Clears any unnmaed bookmarks that exist on the point's current line location |
| Copy | Copies a range of text to the Clipboard |
| CreateEditPoint | Creates a new EditPoint object at the same location as the current EditPoint object |
| Cut | Cuts a range of text and places it on the Clipboard |
| Delete | Deletes a range of text from the document |
| DeleteWhitespace | Deletes any whitespace found around the edit point |
| EndOfDocument | Moves the edit point to the end of the document |
| EndOfLine | Moves the edit point to the end of the current line |
| EqualTo | A Boolean value indicating whether the edit point's AbsoluteCharOffset value is equal to another edit point's offset |
| FindPattern | Finds any matching string patterns in the document |
| GetLines | Returns a string representing the text between two lines in the document |
| GetText | Returns a string representing the text between the edit point and another location in the document |
| GreaterThan | Returns a Boolean value indicating whether the edit point's AbsoluteCharOffset value is greater than another edit point's offset |
| Indent | Indents the selected lines by the given number of levels |