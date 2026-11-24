```
[1] TRUE
```

```
text_edit$textCursor()$selection()$toPlainText()
```

```
[1] "qui"
```

The second parameter to find takes a combination of flags from QTextDocument::FindFlag, with values "FindBackward", "FindCaseSensitively", and "FindWholeWords".

**Context menus** As we introduce in Section 16.3 of Chapter 16, we can enable a dynamic context menu on a widget by overriding the contextMenuEvent virtual. For our demonstration, we aim to list candidate completions based on the currently selected text:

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
    action <- Qts$Action(completion, this)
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