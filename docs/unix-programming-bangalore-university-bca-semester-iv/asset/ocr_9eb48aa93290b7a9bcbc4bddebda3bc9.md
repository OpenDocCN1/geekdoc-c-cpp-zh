# EDITING FILES

To edit the file, you need to be in the insert mode. There are many ways to enter insert mode from the command mode:

| Command | Description |
|---|---|
| i | Inserts text before current cursor location. |
| I | Inserts text at beginning of current line. |
| a | Inserts text after current cursor location. |
| A | Inserts text at end of current line. |
| o | Creates a new line for text entry below cursor location. |
| O | Creates a new line for text entry above cursor location. |

# DELETING CHARACTERS

Here is the list of important commands which can be used to delete characters and lines in an opened file:

| Command | Description |
|---|---|
| x | Deletes the character under the cursor location. |
| X | Deletes the character before the cursor location. |
| dw | Deletes from the current cursor location to the next word. |
| d^ | Deletes from current cursor position to the beginning of the line. |
| d$ | Deletes from current cursor position to the end of the line. |
| D | Deletes from the cursor position to the end of the current line. |
| dd | Deletes the line the cursor is on. |

As mentioned above, most commands in vi can be prefaced by the number of times you want the action to occur. For example, 2x deletes two character under the cursor location and 2dd deletes two lines the cursor is on.

I would highly recommend to exercise all the above commands properly before proceeding further.

# CHANGE COMMANDS

You also have the capability to change characters, words, or lines in vi without deleting them. Here are the relevant commands: