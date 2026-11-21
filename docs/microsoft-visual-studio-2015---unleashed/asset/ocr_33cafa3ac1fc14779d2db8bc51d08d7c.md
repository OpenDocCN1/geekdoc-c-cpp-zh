# The Text Editor

There are a few text-editing features that we all take for granted: selecting parts of an existing body of text, inserting text into a document, copying and pasting text, and so on. As you would expect, the text editor window supports all these features in a way that is familiar to anyone who has used a Windows-based word processor.

You select text, for instance, by using the following familiar actions:

+   1. Place the cursor at the start of the text you want to select.
+   2. While holding down the left mouse button, sweep the mouse to the end of the text you want to select.
+   3. Release the left mouse button.

In addition to this “standard” selection method, the Visual Studio text editor supports “column mode” selection. In column mode, instead of selecting text in a linear fashion from left to right, line by line, you drag a selection rectangle across a text field. Any text character caught within the selection rectangle is part of the selected text. This is called column mode because it allows you to create a selection area that captures columns of text characters instead of just lines. The procedure is largely the same:

+   1. Place the cursor at the start of the text you want to select.
+   2. While holding down the Alt key and the left mouse button, expand the bounds of the selection rectangle until it includes the desired text.
+   3. Release the left mouse button and the Alt key.

After you’ve selected text, you can copy, cut, or drag it to a new location within the text editor. As with text selection, the commands for cutting, copying, and pasting text remain unchanged from their basic standard implementations in other Windows applications: you first select text, and then you cut or copy it using the Edit menu, the toolbar, or the text editor’s shortcut menu. You can also quickly copy an entire line within the editor by positioning your cursor anywhere on the line and, with nothing selected in the editor, use Ctrl+C.

By dragging a text selection, you can reposition it within the current text editor, place it in a previously opened text editor window, or even drag the selection into the command or watch windows. Moving lines of code around the editor is also accomplished with the Alt+Up Arrow or Alt+Down Arrow keys; these will move the current line up or down within the editor.

# Line Wrapping and Virtual Space

The default behavior of the text editor is not to automatically wrap any text for you. In other words, as you type, your text or code simply keeps trailing on to the right of the editor. If you exceed the bounds of the currently viewable area, the editor window scrolls to the right to allow you to continue typing. However, the text editor window can behave more like a word processor, in which the document content is typically constrained horizontally to its virtual sheet of paper.