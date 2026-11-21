
## Chapter 6. Introducing the Editors and Designers

- Getting Started with the Basics
- Coding with the Code Editor
- Creating and Editing XML Documents and Schema
- Working with Cascading Style Sheets
- Developing Windows Client Applications
- Developing Web Forms
- Authoring WinForms Components and Controls
- Creating Classes with the Class Designer

Although Visual Studio provides an impressive array of functionality for nearly all areas of the development process, its editors and designers are the real heart of the IDE. They are the bread-and-butter tools of the programmer: they enable you to write code, edit resources, design user interfaces, and construct schemas. And, of course, each of these tools has key features designed to boost your productivity and the quality of your output.

This chapter is squarely focused on using these editors and designers to create solutions within the IDE.

## Getting Started with the Basics

Broadly speaking, a Visual Studio editor is a text editor (think word processor) that enables you to write specific output efficiently (Visual Basic code, Hypertext Markup Language [HTML], XAML, and so on). A designer, in contrast, is a visual editor that enables you to work directly with visual concepts instead of text. Many document types are supported by both designers and editors: you can build a form, for instance, by using the drag-and-drop convenience of the Windows Forms Designer or by handcrafting the code within a text editor; or you can build an XML file using the same mechanisms.

The Visual Studio text editor provides the core text-editing functionality for all the editors. This functionality is then inherited and added upon to create editors specific for a given document type. Thus, you have a code editor for source code files, an XML editor for markup, a Cascading Style Sheets (CSS) editor for style sheets, and so on.

Likewise, designers manifest themselves in ways specific to their roles. The HTML designer is part text editor and part graphical tool, and the Windows and web forms designers are superb what-you-see-is-what-you-get (WYSIWYG) form builders.

## The Text Editor

There are a few text-editing features that we all take for granted: selecting parts of an existing body of text, inserting text into a document, copying and pasting text, and so on. As you would expect, the text editor window supports all these features in a way that is familiar to anyone who has used a Windows-based word processor.

You select text, for instance, by using the following familiar actions:

- 1. Place the cursor at the start of the text you want to select.
- 2. While holding down the left mouse button, sweep the mouse to the end of the text you want to select.
- 3. Release the left mouse button.

In addition to this “standard” selection method, the Visual Studio text editor supports “column mode” selection. In column mode, instead of selecting text in a linear fashion from left to right, line by line, you drag a selection rectangle across a text field. Any text character caught within the selection rectangle is part of the selected text. This is called column mode because it allows you to create a selection area that captures columns of text characters instead of just lines. The procedure is largely the same:

- 1. Place the cursor at the start of the text you want to select.
- 2. While holding down the Alt key and the left mouse button, expand the bounds of the selection rectangle until it includes the desired text.
- 3. Release the left mouse button and the Alt key.

After you’ve selected text, you can copy, cut, or drag it to a new location within the text editor. As with text selection, the commands for cutting, copying, and pasting text remain unchanged from their basic standard implementations in other Windows applications: you first select text, and then you cut or copy it using the Edit menu, the toolbar, or the text editor’s shortcut menu. You can also quickly copy an entire line within the editor by positioning your cursor anywhere on the line and, with nothing selected in the editor, use Ctrl+C.

By dragging a text selection, you can reposition it within the current text editor, place it in a previously opened text editor window, or even drag the selection into the command or watch windows. Moving lines of code around the editor is also accomplished with the Alt+Up Arrow or Alt+Down Arrow keys; these will move the current line up or down within the editor.

## Line Wrapping and Virtual Space

The default behavior of the text editor is not to automatically wrap any text for you. In other words, as you type, your text or code simply keeps trailing on to the right of the editor. If you exceed the bounds of the currently viewable area, the editor window scrolls to the right to allow you to continue typing. However, the text editor window can behave more like a word processor, in which the document content is typically constrained horizontally to its virtual sheet of paper.

### Tip

With word wrapping turned on, Visual Studio automatically wraps your text onto the next line. You can also have the IDE place a visual glyph to indicate that a wrap has taken place. Both of these options are controlled on the Options dialog box, under the Text Editor, All Languages, General page (shown in Figure 6.1).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_247_0.png)

### FIGURE 6.1 Editor Options dialog box.

If you override the default behavior, turn wrapping on, and then type a line of code that exceeds the editor's width, you can see that the editor window (see Figure 6.2) automatically wraps the source to fit within the boundaries of the window and provides an icon to the far right of the editor to indicate that a wrap has taken place. Word wrapping is useful for keeping all your code in plain sight (without the need for scrolling horizontally).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_248_0.png)

### FIGURE 6.2 Word wrapping in the editor.

The other option on the Text Editor Options dialog box, Enable Virtual Space, is a mutually exclusive feature to word wrapping. That is, you can enable virtual space or word wrapping, but not both. Virtual space refers to the capability to type text anywhere within the editor window without entering a bunch of spaces or tabs in the text area. This feature is useful when you want to place, for example, a code comment to the right of a few lines of code. Instead of tabbing each code comment over (or inserting padding spaces before them) to get them to indent and line up nicely, you can simply place the cursor at the exact column within the text editor where you want your comments to appear. See Figure 6.3 for an example; the code comment “floating in virtual space” that you see in the screenshot is not preceded by spaces or tabs. It was simply typed directly into its current position.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_249_0.png)

### FIGURE 6.3 Virtual spacing in the editor window.

## Visual Studio Designers

Designers are much more visual in nature than the text editors within Visual Studio; they provide a graphical perspective of a particular solution artifact. Thus, a form appears within a designer just as it would to the end user, as visual constructs made up of buttons, borders, menus, and frames. The code to implement the items shown in a designer is actually written by Visual Studio.

Like the various editors, the designers are similar in form and function. They occupy space within the tabbed documents area of the IDE (just as the editors do). They might take on different behaviors depending on their target use. The Windows Forms Designer and the component designer appear nearly the same, but there are subtle differences in their uses.

## Coding with the Code Editor

Writing code and creating other syntax-based files is really all about typing text. The text editor window is the Visual Studio tool directly on point for creating source code text files. It is the keystone of development inside the IDE. It supports text entry and basic text operations such as selecting text regions, dragging and dropping text fragments, and setting tab stops. With basic text features alone, the editor would be sufficient to code. However, it is the advanced features layered on top for debugging, code formatting, code guidance, and customization that really make this tool shine.

As we mentioned previously, the text editor actually has a few different personalities within the IDE. The code editor is designed to support creating and editing of source code files, the XML editor is targeted at XML files, and the CSS editor is targeted at CSS files. Although there are subtle differences in the way that code or markup is displayed in these windows, they all share the user interface and the same set of editing functionality.
