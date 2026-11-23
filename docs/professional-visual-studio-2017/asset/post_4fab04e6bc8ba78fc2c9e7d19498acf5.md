
```csharp
private readonly string value3 = String.Empty;
private readonly string value2 = String.Empty;
private readonly string value1 = String.Empty;
private readonly string value4 = String.Empty;
private readonly string value5 = String.Empty;
```

### FIGURE 4-13

## Multiline Editing

Multiline editing extends the abilities of block selection. With block selection, after selecting a vertical block of text you can only delete, cut, or copy the block. With multiline editing you can type after selecting a vertical block of text, which will replace the selected text with what's typed on each line, as shown in Figure 4-14. This can be handy for changing a group of variables from `readonly` to `const`, for example.

```csharp
private const string value3 = String.Empty;
private const string value2 = String.Empty;
private const string value1 = String.Empty;
private const string value4 = String.Empty;
private const string value5 = String.Empty;
```

### FIGURE 4-14

> NOTE
> You can also insert text across multiple lines by creating a block with zero width and simply starting to type.

## The Clipboard Ring

Visual Studio keeps track of the last 20 snippets of text that have been copied or cut to the clipboard. To paste text that was previously copied to the clipboard but overwritten, instead of the normal Ctrl+V when pasting, use Ctrl+Shift+V. Pressing V while holding down Ctrl+Shift cycles through the entries.

## Full-Screen View

You can maximize the view for editing the code by selecting View . Full Screen, or using the Shift+Alt+Enter shortcut. This effectively maximizes the code editor window, hiding the other tool windows and the toolbars. To return to the normal view, press Shift+Alt+Enter again, or click the Full-Screen toggle button that has been added to the end of the menu bar.

## Go to Definition

To quickly navigate to the definition of the class, method, or member under the cursor, right-click and select Go to Definition, or simply press F12.

## Find All References

You can find where a method or property is called by right-clicking its definition and selecting Find All References from the drop-down menu, or placing the cursor in the method definition and pressing Shift+F12. This activates the Find All References window (see Figure 4-15) and displays the locations throughout your solution where that method or property is referenced.

![](img/4b094f2fedf2a850ca45ab75a3c83389_165_0.png)

### FIGURE 4-15

The Find All References window has significantly changed in Visual Studio 2017. Where the references used to be in a flat list, you now have the ability to see them in a hierarchy. And you can change the default of Project then Definition by selecting one of the choices in the Group By combo box at the top center of the window. Or you can create your own grouping by right-clicking the results and using the Grouping option in the context menu.

You can then double-click a reference in the results window to navigate to that result in the code editor window. Or, if you just need to see a glimpse of the context for the reference, you can hover over the reference and the code around the reference appears as a tooltip.

## CODE NAVIGATION

Microsoft takes the view that Visual Studio is a productivity tool for developers rather than being only a place where code is edited. For this reason, there are a large number of features targeted at helping developers do common tasks faster. Visual Studio 2017 focuses on helping developers understand and discover code more effectively. This section goes over these features and how they might best be used.

## Peek Definition

As you investigate code, there is frequently a need to quickly check on an invoked method. When you right-click the method and select Go to Definition from the context menu, the file containing the method opens and the method appears in the code editor. However, the file you were editing is no longer in focus. Although this is definitely not an insurmountable problem, it is an inconvenience.

![](img/4b094f2fedf2a850ca45ab75a3c83389_167_0.png)

### FIGURE 4-16

Aside from allowing you to view the code, Peek Definition enables you to edit the code while you peek at it. And, while you hover over a method in the peek window, you can right-click and select Peek Definition to drill down into that method. When you are more than one level deep, a collection of blue and white circles appears (see Figure 4-17). Clicking on the circles enables you to easily navigate backward and forward through the call hierarchy.

![](img/4b094f2fedf2a850ca45ab75a3c83389_168_0.png)

### FIGURE 4-17

Finally, if you want to promote the peeked file to the main editor window, there is a Promote to Document icon just to the right of the file name on the Peek Window tab.

## Enhanced Scrollbar

The enhanced scrollbar, with its visual cues that provide information about the file that you are editing, is a very popular productivity tool. The visual cues include the location of errors and warnings, breakpoints, bookmarks, and search results. Figure 4-18 illustrates some of the different markers on the enhanced scrollbar.

![](img/4b094f2fedf2a850ca45ab75a3c83389_169_0.png)

### FIGURE 4-18

The scrollbar in Visual Studio 2017 includes the Map mode feature, which is turned off by default. To enable it, you go to the Text Editor . All Languages . Scroll Bars node in the Tools . Options Dialog box, as shown in Figure 4-19. This particular node controls Map mode for every language. However, Map mode can be turned on or off for each language by going into the Scroll Bars node within the specific language.

![](img/4b094f2fedf2a850ca45ab75a3c83389_170_0.png)

### FIGURE 4-19

In the Behavior section, a radio button allows you to toggle between the Vertical Scrollbar mode and the Map mode. When Map mode is enabled, you can also configure the preview tooltip and specify the size of the source code map (which also works out to be how wide the scrollbar is). Figure 4-20 shows the toolbar with all of these functions enabled.

![](img/4b094f2fedf2a850ca45ab75a3c83389_171_0.png)

### FIGURE 4-20

A subtle feature is that Map mode is used wherever the code editor scrollbar exists. This includes the scroll bar in the Peek Definition screen.

The source code map is intended to provide a high-level, visual representation of the code that is being edited. You are not supposed to be able to make out the code itself — only the shape of the code is discernible. The intent is for this shape to assist you as you navigate through the file.

You can also see a preview tip. As you move your mouse up and down along the scrollbar (not click-dragging the mouse, but just hovering), a tooltip window appears that shows a preview of the code at the point where your mouse is (see Figure 4-21).

![](img/4b094f2fedf2a850ca45ab75a3c83389_172_0.png)

### FIGURE 4-21

The idea behind the preview feature is to enable you to quickly recognize the code you are looking for without needing to scroll through the entire code window. Experientially, it works well for determining if your mouse is hovering over the part of the code you want to edit next. It is not really useful (nor is it intended to be) if you are looking for a particular variable or function. There are better ways to navigate through the code file for that purpose.

The capability to click to scroll is inherent in the preview window. As you are hovering over the different parts of your code file, you can change the view of the entire code window by clicking; for example, instead of moving the scrollbar handle up and down, you can click the position in the file you want to move to.

## Structure Visualizer

On the opposite side of the code editor is the Structure Visualizer. This
