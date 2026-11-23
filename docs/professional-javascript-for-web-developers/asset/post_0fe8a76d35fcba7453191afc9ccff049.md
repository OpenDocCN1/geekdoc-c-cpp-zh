
Each browser supports a different set of commands. The most commonly supported commands are listed in the following table.

| COMMAND | VALUE (THIRD ARGUMENT) | DESCRIPTION |
|---|---|---|
| backcolor | A color string | Sets the background color of the document. |
| bold | null | Toggles bold text for the text selection. |
| copy | null | Executes a clipboard copy on the text selection. |
| createlink | A URL string | Turns the current text selection into a link that goes to the given URL. |
| cut | null | Executes a clipboard cut on the text selection. |
| delete | null | Deletes the currently selected text. |
| fontname | The font name | Changes the text selection to use the given font name. |
| fontsize | 1 through 7 | Changes the font size for the text selection. |
| forecolor | A color string | Changes the text color for the text selection. |
| formatblock | The HTML tag to surround the block with; for example, <h1> | Formats the entire text box around the selection with a particular HTML tag. |
| indent | null | Indents the text. |
| inserthorizontalrule | null | Inserts an <hr> element at the caret location. |
| insertimage | The image URL | Inserts an image at the caret location. |
| insertorderedlist | null | Inserts an <ol> element at the caret location. |
| insertparagraph | null | Inserts a <p> element at the caret location. |
| insertunorderedlist | null | Inserts an <ul> element at the caret location. |
| italic | null | Toggles italic text for the text selection. |
| justifycenter | null | Centers the block of text in which the caret is positioned. |
| justifyleft | null | Left-aligns the block of text in which the caret is positioned. |
| outdent | null | Outdents the text. |
| paste | null | Executes a clipboard paste on the text selection. |
| removeformat | null | Removes block formatting from the block in which the caret is positioned. This is the opposite of formatblock. |
| selectall | null | Selects all of the text in the document. |
| underline | null | Toggles underlined text for the text selection. |
| unlink | null | Removes a text link. This is the opposite of createlink. |

The clipboard commands are very browser-dependent. Opera doesn't implement any of the clipboard commands, and Firefox has them disabled by default. (You must change a user preference to enable them.) Safari and Chrome implement cut and copy but not paste. Note that even though these commands aren't available via document.execCommand(), they still work with the appropriate keyboard shortcuts.

These commands can be used at any time to modify the appearance of the iframe rich text area, as in this example:

![](img/aa3758c8bb399783ef1ddf650540c2c3_586_0.png)

```
//toggle bold text in an iframe
frames["richedit"].document.execCommand("bold", false, null);

//toggle italic text in an iframe
frames["richedit"].document.execCommand("italic", false, null);

//create link to www.wrox.com in an iframe
frames["richedit"].document.execCommand("createlink", false,
    "http://www.wrox.com");

//format as first-level heading in an iframe
frames["richedit"].document.execCommand("formatblock", false, "<h1>");
```

RichTextEditing.example01.htm

You can use the same methods to act on a contenteditable section of the page, just use the document object of the current window instead of referencing the iframe:

```
//toggle bold text
document.execCommand("bold", false, null);

//toggle italic text
document.execCommand("italic", false, null);

//create link to www.wrox.com
document.execCommand("createlink", false,
"http://www.wrox.com");

//format as first-level heading
document.execCommand("formatblock", false, "<h1>");
```

Note that even when commands are supported across all browsers, the HTML that the commands produce is often very different. For instance, applying the bold command surrounds text with <strong> in Internet Explorer and Opera, with <b> in Safari and Chrome, and with a <span> in Firefox. You cannot rely on consistency in the HTML produced from a rich text editor, because of both command implementation and the transformations done by innerHTML.

There are some other methods related to commands. The first is queryCommandEnabled(), which determines if a command can be executed given the current text selection or caret position. This method accepts a single argument, the command name to check, and returns true if the command is allowed given the state of the editable area or false if not. Consider this example:

```
var result = frames["richedit"].document.queryCommandEnabled("bold");
```

This code returns true if the “bold” command can be executed on the current selection. It’s worth noting that queryCommandEnabled() indicates not if you are allowed to execute the command but only if the current selection is appropriate for use with the command. In Firefox, queryCommandEnabled(“cut”) returns true even though it isn’t allowed by default.

The queryCommandState() method lets you determine if a given command has been applied to the current text selection. For example, to determine if the text in the current selection is bold, you can use the following:

```
var isBold = frames["richedit"].document.queryCommandState("bold");
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_587_0.png)

If the “bold” command was previously applied to the text selection, then this code returns true. This is the method by which full-featured rich text editors are able to update buttons for bold, italic, and so on.

The last method is queryCommandValue(), which is intended to return the value with which a command was executed. (The third argument in execCommand is in the earlier example.) For instance, a range of text that has the “fontsize” command applied with a value of 7 returns “7” from the following:

```
var fontSize = frames["richedit"].document.queryCommandValue("fontsize");
```

This method can be used to determine how a command was applied to the text selection, allowing you to determine whether the next command is appropriate to be executed.

## Rich Text Selections

You can determine the exact selection in a rich text editor by using the `getSelection()` method of the iframe. This method is available on both the `document` object and the `window` object and returns a Selection object representing the currently selected text. Each `Selection` object has the following properties:

- anchorNode — The node in which the selection begins.
- anchorOffset — The number of characters within the anchorNode that are skipped before the selection begins.
- focusNode — The node in which the selection ends.
- focusOffset — The number of characters within the focusNode that are included in the selection.
- isCollapsed — Boolean value indicating if the start and end of the selection are the same.
- rangeCount — The number of DOM ranges in the selection.

The properties for a Selection don't contain a lot of useful information. Fortunately, the following methods provide more information and allow manipulation of the selection:

- addRange(range) — Adds the given DOM range to the selection.
- collapse(node, offset) — Collapses the selection to the given text offset within the given node.
- collapseToEnd() — Collapses the selection to its end.
- collapseToStart() — Collapses the selection to its start.
- containsNode(node) — Determines if the given node is contained in the selection.
- deleteFromDocument() — Deletes the selection text from the document. This is the same as execCommand(“delete”, false, null).
- extend(node, offset) — Extends the selection by moving the focusNode and focusOffset to the values specified.
- getRangeAt(index) — Returns the DOM range at the given index in the selection.
- removeAllRanges() — Removes all DOM ranges from the selection. This effectively removes the selection, because there must be at least one range in a selection.
- removeRange(range) — Removes the specified DOM range from the selection.
- selectAllChildren(node) — Clears the selection and then selects all child nodes of the given node.
- toString() — Returns the text content of the selection.
