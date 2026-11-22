Although the JupyterLab text editor is not as robust as the one in Spyder (Chapter 4), it's more sophisticated than a simple editor such as Notepad. If you click **Settings** on the menu bar, you'll see several submenus for altering your appearance and behavior, as illustrated in Figure 6-20.

| Settings | Help |
|---|---|
| JupyterLab Theme | > |
| Language | > |
| Autosave Documents | > |
| Show Active File in File Browser | |
| Console Run Keybindings | > |
| text editor indentation | > |
| Auto Close Brackets | |
| Increase Text Editor Font Size | |
| Decrease Text Editor Font Size | |
| Text Editor Key Map | > |
| Text Editor Theme | > |
| Increase Terminal Font Size | |
| Decrease Terminal Font Size | |
| Terminal Theme | > |
| Enable extension Manager | |
| Save Widget State Automatically | |
| Advanced Settings Editor | Ctrl+, |

Figure 6-20: The Settings menu

There's a Key Map that lets you use the same keys as those used by the Sublime Text, vim, and emacs editors. There are multiple Editor Theme choices, options to change the font size, set tab indentation levels, and automatically close brackets. Under the Advanced Settings Editor, you can change the editor's configuration file. Keyboard shortcuts are also available and depend on which key mapping you chose. You can perform an online search for a list of each key's key bindings.

By default, the editor uses the Plain Text syntax highlighting style, but you can choose from an exhaustive list by selecting **View** ▸ **Text Editor Syntax Highlighting** (or **Text Editor Theme**) from the menu bar. Going forward, I will use the default JupyterLab theme, key map, and syntax highlighting. For more on highlighting, see Chapter 3.

Back to our script. You have several options for running the code that you wrote in the editor. In the following sections, we'll look at options involving a terminal and a notebook.

# Running a Script in a Terminal

To run the saved *pythagoras.py* file in a terminal emulator, on the menu bar, select **File** ▸ **New** ▸ **Terminal**. Next, click in the terminal pane and enter the following:

```
python pythagoras.py
```