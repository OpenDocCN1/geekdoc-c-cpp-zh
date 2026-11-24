![](bbox=[0.153, 0.092, 0.893, 0.178])

Figure 8.4: Illustration of adding an icon to a GtkEntry instance to indicate whether the text entered is valid.

Sometimes the length of the text needs to be constrained to some number of characters. The max argument to gtkEntry specifies this, but that usage is deprecated, in favor of the setMaxLength method.

**The GtkEditable interface** Editing text programmatically relies on the GtkEditable interface, which GtkEntry implements. The method insertText inserts text before a position specified by a 0-based index. The return value is a list with the component position indicating the position after the new text. The deleteText method deletes text between two positions.

The GtkEditable interface supports three signals: changed when text is changed, delete-text for delete events, and insert-text for insert events. It is possible to prevent the insertion or deletion of text by connecting the corresponding signal and stopping the signal propagation with gSignalStopEmission.

**Advanced GtkEntry features** GtkEntry has a number of features beyond basic text entry, including: completion, buffer sharing, icons, and progress reporting. We discuss completion in Section 9.4 and shared buffers in Section 9.5. The progress reporting API, introduced with version 2.16, is virtually identical to that of GtkProgressBar, introduced in Section 8.4. We treat icons here. This feature has been present since version 2.16.

We can set an icon on an entry from a GdkPixbuf, stock ID, icon name, or GIcon (Figure 8.4). Two icons are possible, one at the beginning (primary) and one at the end (secondary). A common use would be to place a search icon in an entry widget, were it used for searching. In our example below, an entry might listen to its input and update its icon to indicate whether the entered text is valid (in this case, consisting only of letters):

```
validatedEntry <- gtkEntry()
gSignalConnect(validatedEntry, "changed", function(entry) {
  text <- entry$getText()
  if (nchar(gsub("[a-zA-Z]", "", text))) {
    entry$setIconFromStock("primary", "gtk-no")
    entry$setIconTooltipText("primary",
```