+   SelectedText: Gets or sets a value indicating the currently selected text in the control.
+   SelectionColor: Gets or sets the text color of the current text selection or insertion point.
+   SelectionFont: Gets or sets the font of the current text selection or insertion point.
+   SelectionLength: Gets or sets the number of characters selected in the text box.
+   SelectionStart: Gets or sets the starting point of text selected in the text box.
+   Tag: Stores a string expression.
+   Text: Gets or sets the current text in the text box.
+   TextAlign: Gets or sets the alignment of text in the text box.
+   TextLength: Gets length of text in text box.

# RichTextBox Methods:

+   AppendText: Appends text to the current text of text box.
+   Clear: Clears all text in text box.
+   Copy: Copies selected text to clipboard.
+   Cut: Moves selected text to clipboard.
+   Focus: Places the cursor in a specified text box.
+   LoadFile: Loads the contents of a file into the RichTextBox control.
+   Paste: Replaces the current selection in the text box with the contents of the Clipboard.
+   SaveFile: Saves the contents (including all formatting) of the RichTextBox to a file.
+   Undo: Undoes the last edit operation in the text box.

# RichTextBox Events:

+   Click: Occurs when the user clicks the text box.
+   Focused: Occurs when the control receives focus.
+   KeyDown: Occurs when a key is pressed down while the control has focus.
+   KeyPress: Occurs when a key is pressed while the control has focus – used for key trapping.
+   Leave: Triggered when the user leaves the text box. This is a good place to examine the contents of a text box after editing.
+   TextChanged: Occurs when the Text property value has changed (default event).

Note particularly the LoadFile and SaveFile methods. SaveFile will save the contents of the rich text box control as an rtf (rich text format) file. Almost all word processing programs can open such a document. The format for a rich text box control named rtbExample is: rtbExample.SaveFile(FileName); where FileName is a complete path to the file. To open a previously saved file, the format is: