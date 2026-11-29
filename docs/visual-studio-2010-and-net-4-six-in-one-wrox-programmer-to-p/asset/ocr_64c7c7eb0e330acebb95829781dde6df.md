Commands with shortcut key combinations that are part of the Global scope can be superseded by commands in other scopes, depending on the current context of the IDE. For example, if you are editing a file, commands that are part of the Text Editor scope have precedence over commands in the Global scope that start with the same key combination. For example, if several Global commands have key combinations that start with Ctrl + K and the Text Editor also has several commands with key combinations that start with Ctrl + K, when you are editing code the Text Editor key combinations will work, and the Global key combinations will be ignored.

# Working with Keyboard Shortcuts

The Keyboard page under the Environment category in the Tools > Options dialog is your starting point for managing keyboard shortcuts. This page contains every piece of information you need to do the following:

+   - Determine the shortcut key assigned to a command
+   - Change shortcut keys of commands
+   - Create new custom shortcut keys

Figure 5-23 shows the Keyboard page displaying information about the Edit.CommentSelection command.

![](bbox=[0.15, 0.48, 0.8, 0.83])

FIGURE 5-23: The Keyboard option page

The combo box at the top of the page lets you choose the keyboard mapping scheme to use while working in the IDE. If you click the Reset button, you can reset the mapping schemes to their initial state.