| Command | Description |
| :--- | :--- |
| cc | Removes contents of the line, leaving you in insert mode. |
| cw | Changes the word the cursor is on from the cursor to the lowercase w end of the word. |
| r | Replaces the character under the cursor. vi returns to command mode after the replacement is entered. |
| R | Overwrites multiple characters beginning with the character currently under the cursor. You must use Esc to stop the overwriting. |
| s | Replaces the current character with the character you type. Afterward, you are left in insert mode. |
| S | Deletes the line the cursor is on and replaces with new text. After the new text is entered, vi remains in insert mode. |

# COPY AND PAST COMMANDS

You can copy lines or words from one place and then you can past them at another place using following commands:

| Command | Description |
| :--- | :--- |
| yy | Copies the current line. |
| yw | Copies the current word from the character the lowercase w cursor is on until the end of the word. |
| p | Puts the copied text after the cursor. |
| P | Puts the yanked text before the cursor. |

# ADVANCED COMMANDS

There are some advanced commands that simplify day-to-day editing and allow for more efficient use of vi:

| Command | Description |
| :--- | :--- |
| J | Join the current line with the next one. A count joins that many lines. |
| << | Shifts the current line to the left by one shift width. |
| >> | Shifts the current line to the right by one shift width. |
| ~ | Switch the case of the character under the cursor. |
| ^G | Press CNTRL and G keys at the same time to show the current filename and the status. |