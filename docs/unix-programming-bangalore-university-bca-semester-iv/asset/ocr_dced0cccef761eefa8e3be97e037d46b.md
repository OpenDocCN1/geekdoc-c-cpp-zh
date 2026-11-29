| Command | Description |
|---|---|
| U | Restore the current line to the state it was in before the cursor entered the line. |
| u | Undo the last change to the file. Typing 'u' again will re-do the change. |
| J | Join the current line with the next one. A count joins that many lines. |
| :f | Displays current position in the file in % and file name, total number of file. |
| :f filename | Renames current file to filename. |
| :w filename | Write to file filename. |
| :e filename | Opens another file with filename. |
| :cd dirname | Changes current working directory to dirname. |
| :e # | Use to toggle between two opened files. |
| :n | In case you open multiple files using vi, use :n to go to next file in the series. |
| :p | In case you open multiple files using vi, use :p to go to previous file in the series. |
| :N | In case you open multiple files using vi, use :N to go to previous file in the series. |
| :r file | Reads file and inserts it after current line |
| :nr file | Reads file and inserts it after line n. |

# WORD AND CHARACTER SEARCHING

The vi editor has two kinds of searches: string and character. For a string search, the / and ? commands are used. When you start these commands, the command just typed will be shown on the bottom line, where you type the particular string to look for.

These two commands differ only in the direction where the search takes place:

+   - The / command searches forwards (downwards) in the file.
+   - The ? command searches backwards (upwards) in the file.

The n and N commands repeat the previous search command in the same or opposite direction, respectively. Some characters have special meanings while using in search command and preceded by a backslash (\\ ) to be included as part of the search expression.