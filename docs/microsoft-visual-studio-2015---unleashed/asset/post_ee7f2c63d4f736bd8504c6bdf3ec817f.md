
## Tag Navigation

One problem with large or complex markup files, be they web forms, XAML files, or XML documents, is navigation through the multiple levels and layers of nested tags. Envision a web page containing a button within a table within a table within a table. When you are editing the HTML (through either the designer or the editor), how can you tell exactly where you are? Put another way, how can you tell where the current focus is within the markup hierarchy?

### Using the Tag Navigator

The tag navigator is Visual Studio's answer to this question. The navigator appears as a series of buttons at the bottom of the XAML, web, and XML Schema designers. A breadcrumb trail of tags is shown that leads from the tag that currently has focus all the way to the outermost tag. If this path is too long to display within the confines of the editor window, it is truncated at the parent tag side; a button enables you to display more tags toward the parent.

Figure 7.9 shows the tag navigator as implemented by the web designer. While you're editing the OK button in the sample login page, the tag navigator shows the path all the way back to the parent enclosing <html> tag.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_321_0.png)

FIGURE 7.9 The web designer's tag navigator in action.

Each tag button displayed by the navigator can be used to directly select the inclusive or exclusive contents of that tag. A drop-down triggered by the button contains options for selecting the tag or selecting the tag content. The former causes the tag itself, in addition to all of its enclosed content, to be selected. The latter excludes the tag begin and end but still selects all its enclosed content.

The navigator is a great mechanism for quickly moving up and down within a large tag tree.

### Using the Document Outline Window

The document outline window displays a tree-view representation of the elements on a web page, XAML window, or Windows form. This hierarchical display is a great navigation tool because it enables you to take in the entire structure of your document in one glance and immediately jump to any of the elements within the page.

To use the document outline window, choose Document Outline from the View, Other Windows menu. Figure 7.10 shows a sample outline for a window constructed with XAML.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_322_0.png)

FIGURE 7.10 The document outline of a XAML-based UI.

Clicking an element navigates to that element (and selects it) within the designer window, and, of course, you can expand or collapse the tree nodes as needed.

### Note

The features and look and feel of the document outline window change by document type. For instance, the XAML document outline shows a thumbnail image of the UI element when you hover over the node in the outline window. It also toggles visibility of any line item by clicking the “eye” icon located to the right of every line in the outline window. The Windows Forms outline window always allows you to move and reparent items within the form. Using just the outline window, you could move a button from within one tab container and place it within another by dragging the corresponding node to the new parent in the outline.

## Smart Tasks and Light Bulbs

Smart tasks and light bulbs (a new addition to Visual Studio starting with version 2015) are menu- or IntelliSense-driven features for automating common control configuration and coding tasks within the IDE. Both designers and editors implement these features in different ways. In the following sections, we examine a few of the ways that these IDE aids make your life easier, starting with smart tasks and designers.

### HTML Designer

As controls are placed onto the HTML designer, a pop-up list of common tasks appears. These tasks, collectively referred to as *smart tasks*, allow you to “set the dials” for a given control to quickly configure it for the task at hand.

You use the common tasks list to quickly configure a control’s properties as well as walk through common operations you might perform with it. For example, when you add a GridView control to a web page, a common task list appears that allows you to promptly enable sorting, paging, or editing for the GridView. When you add a TextBox control to a web page, a common task list appears that enables you to rapidly associate a validation control with the control.

The Windows Forms Designer also plays host to smart tags.

### Windows Forms Designer

With the Windows Forms Designer, the functionality of smart tasks remains consistent; they do, however, take a slightly different form. A form control that supports this functionality shows a smart tag glyph somewhere within its bounds (typically to the top right of the control). This glyph, when clicked, opens a small drop-down of tasks. Figure 7.11 contains a snapshot of the smart tag in action for a tab control.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_324_0.png)

FIGURE 7.11 The smart tag on a tab control.

### Code Editor

The Code Editor is where productivity really starts to come into its own with the concept of light bulbs. Light bulbs (which in prior incarnations of Visual Studio were called Smart Tags) pull together the collective intelligence of the IDE into one central, inline spot where code fixes, refactorings, and code completion suggestions can be provided and acted on quickly and easily.

A good example of the light bulb in action can be found when trying to implementing an interface. Normally, implementing an interface is a fairly code-intensive task. We have to individually create a member within the implementing class to map to each member defined on the interface. With the light bulb concept, we can let the code editor itself do a lot of the work for us. To implement our interface on an existing class, we would add the “implements” syntax like this.

[Click here to view code image](#)

```
class Program : IContosoConsole { }
```

As we type this into the code editor, Visual Studio’s IntelliSense (more to come on this technology in a bit) will automatically flag the interface name with a red underline indicating that potential problems exist. This is because we have not yet followed through on the requirements of the interface. In other words, we have established the “this class implements a specific interface” syntax, but we haven’t actually gone ahead and implement the interface members. Figure 7.12 shows our initial syntax along with the IntelliSense underline/highlight.

### IntelliSense Coding Issue

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_325_0.png)

FIGURE 7.12 The Code Editor catching potential issues with an interface implementation.

If we now hover our cursor over the interface name that has been highlighted for us, we will get a brief summary of what the code editor has identified issue wise, along with the light bulb icon to the left of the issues window (see Figure 7.13). In this case, the editor has correctly identified that our implementing class does not (yet) implement all the required interface members.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_326_0.png)

FIGURE 7.13 An issue identified with the light bulb.

If we click on the light bulb or select the Show potential fixes link within the issues window, we will have a set of actions that Visual Studio recommends to fix the identified issue.

### Note

The light bulb indicator is also accessible in the left margin of the code editor. It works the same way there that it does when you hover over a flagged coding problem: it produces a drop-down list of issues and fixes when you click on it.

In this case, the actions are Implement Interface and Implement Interface Explicitly.

These two options will essentially write the code for us necessary to implement our interface using either an implicit or an explicit style:

- > Implement interface—Member names do not reference the name of the derived interface.
- > Implement interface explicitly—Members are prefixed with the name of the derived interface.

In fact, fixes are visually presented to you within the editor, allowing you to get an actual preview of the code changes that will happen if you select one of the options. See Figure 7.14 to view the light bulb in action.
