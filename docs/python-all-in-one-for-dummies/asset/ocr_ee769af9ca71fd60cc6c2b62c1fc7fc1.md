![](bbox=[0.255, 0.065, 0.775, 0.335])

FIGURE 1-6: A new name appended to the end of the names.txt file.

Typing special characters such as ñ and ó usually involves holding down the Alt key and typing a three- or four-numeric digit; for example, Alt+164 for ñ or Alt+0243 for ó. Exactly how you do this depends on your operating system and editor. You can do a web search for something like type tilde n on Windows or type accented o on Mac for details.

# Using tell() to determine the pointer location

When you look through a file, its contents are read top to bottom and left to right. Python maintains a pointer to keep track of where it is in the file. When you're reading a text file with readline(), the pointer is always the character position of the next line in the file.

If all you've done so far is open the file, the character position will be 0, the start of the file. Each time you execute readline(), the pointer advances to the start of the next row. Here is some code and its output to illustrate:

```
with open('names.txt', encoding='utf-8') as f:
    # Read first line to get started.
    print(f.tell())
    one_line = f.readline()
    # Keep reading one line at a time until there are no more.
    while one_line:
        print(one_line[:-1], f.tell())
        one_line = f.readline()
```