
![](img/b954c997605e3b9e63bd4fa3699aae4a_339_0.png)

Figure 15.10: Context menu showing completion candidates for the token "mean" taken from the current selection.

```
text_edit$lineWrapMode <- Qt$QTextEdit$NoWrap
```

We can fix the wrapping at a certain number of characters by using a wrap mode of FixedColumnWidth and setting the count through lineWrapColumnWidth.

The setAlignment method aligns the current paragraph (the one with the cursor) with values from Qt::Alignment.

### Character attributes

The widget keeps track of a current set of formatting options on an object of class QTextCharFormat. The text-edit methods setCurrentFont, setFontFamily, and setFontWeight, among others, modify the current settings. If called when there is a selection, the change will be applied to the selection in addition to any new text.

### Syntax highlighting

The text-edit widget supports syntax highlighting through the QSyntaxHighlighter class. To implement a specific highlighting rule, we must subclass QSyntaxHighlighter and override the highlightingBlock method to apply highlighting. This is of somewhat special interest, so we will not give an example. For a syntax-highlighting R-code viewer and editor, see qeditor in the qtutils package.

### Searching

The find method will search for a given string and adjust the cursor to select the match. For example, we can search through a standard typesetting string starting at the cursor point for the common word “qui” as follows:

```
text_edit <- Qt$QTextEdit(LoremIpsum)    # some text
text_edit$find("qui", Qt$QTextDocument$FindWholeWords)
```

[1] TRUE

```
text_edit$textCursor()$selection()$toPlainText()
```

[1] "qui"

The second parameter to find takes a combination of flags from QTextDocument::FindFlag, with values "FindBackward", "FindCaseSensitively", and "FindWholeWords".

### Context menus

As we introduce in Section 16.3 of Chapter 16, we can enable a dynamic context menu on a widget by overriding the contextMenuEvent virtual. For our demonstration, we aim to list candidate completions based on the currently selected text:

```
qsetClass("QTextEditWithCompletions", Qt$QTextEdit)
#
qsetMethod("contextMenuEvent", QTextEditWithCompletions,
    function(event) {
    menu <- this$createStandardContextMenu()
    if (this$textCursor()$hasSelection()) {
    selection <- this$textCursor()$selectedText()
    completions <- utils::matchAvailableTopics(selection)
    completions <- setdiff(completions, selection)
    if (length(completions) > 0 && length(completions) < 25) {
    menu$addSeparator() # add actions
    sapply(completions, function(completion) {
    action <- Qt$QAction(completion, this)
    qconnect(action, "triggered", function(checked) {
    insertPlainText(completion)
    })
    menu$addAction(action)
    })
    }
    }
    menu$exec(event$globalPos())
    })
text_edit <- QTextEditWithCompletions()
```

The createStandardContextMenu method returns the base context menu, including functions like copy and paste. We add an action for every possible completion (Figure 15.10). Triggering an action will paste the completion into the document replacing the current selection with the chosen completion candidate.

Many applications have a central window that typically contains a menu bar, toolbar, an application-specific area, and a status bar at the bottom. This is known as an application window and is implemented by the QMainWindow widget. Although any widget in Qt might serve as a top-level window, QMainWindow has explicit support for a menu bar, toolbar and status bar, and also provides a framework for dockable windows.

To demonstrate the QMainWindow framework, we will create a simple spreadsheet application (Figure 16.1). First, we construct a QMainWindow object:

```
main_window <- Qt$QMainWindow()
```

The region between the toolbar and status bar, known as the central widget, is completely defined by the application. We wish to display a spreadsheet, i.e., an editable table:

```
data(mtcars)
model <- qdataFrameModel(mtcars, editable = TRUE)
table_view <- Qt$QTableView()
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_341_0.png)

Figure 16.1: An example of a GUI with menu, tool, and status bars, along with dockable windows, constructed using a QMainWindow instance.

```
table_view$setModel(model)
main_window$setCentralWidget(table_view)
```

We will continue by adding a menu bar and toolbar to our window. This depends on an understanding of how Qt represents actions.

## 16.1 Actions

The buttons in the menu bar and toolbar, as well as other widgets in the GUI, might share the same action. Thus, it is sensible to separate the definition of an action from any individual control. An action is defined by the QAction class. As with other toolkits, an action encapsulates a command that may be shared among parts of a GUI, in this case menu bars, toolbars, and keyboard shortcuts. The properties of a QAction include the label text, icon, toolTip, statusTip, keyboard shortcut, and whether the action is enabled.

We construct an action for opening a file:

```
open_action <- Qt$QAction("Open", main_window)
```

The label text is passed to the constructor along with the parent window. We can specify additional properties, such as the text to display in the status bar when the user moves the mouse over a widget proxying the action:

```
open_action$StatusTip <- "Load a spreadsheet from a CSV file"
```

We could also set an icon:

```
style <- Qt$QApplication$style()
open_action$icon <-
style$standardIcon(Qt$QStyle$SP_DialogOpenButton)
```

Actions emit a triggered signal when activated. The application should connect to this signal to implement the command behind the action:

```
qconnect(open_action, "triggered", function() {
  filename <- Qt$QFileDialog$getOpenFileName()
  table_view$model <-
  qdataFrameModel(read.csv(filename), editable = TRUE)
})
```

### Toggle and radio actions

An action may have a Boolean state, i.e., it may be checkable. This is controlled by the checkable property. When a checkable action is triggered, its state is toggled and the current state is passed to the trigger handler. For example, we could have an action to toggle whether the spreadsheet will be saved on exit:

```
save_on_exit_action <- Qt$QAction("Save on exit", main_window)
save_on_exit_action$setCheckable <- TRUE
```

The checked property reports whether the action has been checked or not. For this type of action, we would query this on exit. For other implementations, where the action should be enacted immediately, we would connect to the changed signal.

A checkable action in isolation behaves much like a check button. If checkable actions are placed together into a QActionGroup, the default behavior is such that only one is checked at once, analogous to a set of radio buttons. We could have an action for controlling the justification mode for the text entry:

```
just_group <- Qt$QActionGroup(main_window)
just_action <- list()
just_action$Left <- Qt$QAction("Left Align", just_group)
just_action$Right <- Qt$QAction("Right Align", just_group)
just_action$Center <- Qt$QAction("Center", just_group)
supply(just_action, function(action) action$setCheckable <- TRUE)
```

Here, we connect to each action's changed signal to broadcast which button was pressed.

```
supply(just_action, function(action)
qconnect(action, "changed", function() {
button_number <-
which(sapply(just_action, '[[' , "checked"))
message("Button ", button_number, " was depressed")
})
})
```

We could also connect to the triggered signal of the action group. The callback is passed the action object.

```
qconnect(just_group, "triggered", function(action) {
message(action$text)
})
```

### Keyboard shortcuts

Every platform has a particular convention for mapping key presses to typical actions. Qt abstracts some common commands via the QKeySequence::StandardKey enumeration, a member of which may refer to multiple key combinations, depending on the command and the platform. We assign the appropriate shortcuts for our "Open" action:

```
open_action$setShortcut(Qt$QKeySequence(Qt$QKeySequence$Open))
```

Whenever the window has focus and the user presses the conventional key sequence, such as Ctrl+O on Windows, our action will be triggered. It is important not to confuse this shortcut mechanism with mnemonics, which
