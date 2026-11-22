In this code, the programmer accidentally wrote /n when he or she meant to write \n. The cout object will simply display the /n characters on the screen. This code will display the following output:

```
Four Score/nAnd seven/nYears ago./n
```

Another common mistake is to forget to put the \n inside quotation marks. For example, the following code will not compile.

```
// Error! This code will not compile.
cout << "Good" << \n;
cout << "Morning" << \n;
```

This code will result in an error because the \n sequences are not inside quotation marks. We can correct the code by placing the \n sequences inside the string literals, as shown here:

```
// This will work.
cout << "Good\n";
cout << "Morning\n";
```

There are many escape sequences in C++. They give you the ability to exercise greater control over the way information is output by your program. Table 2 lists a few of them.

# Table 2 Common Escape Sequences

| Escape Sequence | Name | Description |
| :--- | :--- | :--- |
| \n | Newline | Causes the cursor to go to the next line for subsequent printing. |
| \t | Horizontal tab | Causes the cursor to skip over to the next tab stop. |
| \a | Alarm | Causes the computer to beep. |
| \b | Backspace | Causes the cursor to back up, or move left one position. |
| \r | Return | Causes the cursor to go to the beginning of the current line, not the next line. |
| \\ | Backslash | Causes a backslash to be printed. |
| \' | Single quote | Causes a single quotation mark to be printed. |
| \" | Double quote | Causes a double quotation mark to be printed. |

> WARNING! When using escape sequences, do not put a space between the backslash and the control character.

When you type an escape sequence in a string, you type two characters (a backslash followed by another character). However, an escape sequence is stored in memory as a single character. For example, consider the following string literal:

```
"One\nTwo\nThree\n"
```

The diagram in Figure 3 breaks this string into its individual characters. Notice how each of the \n escape sequences are considered one character.

# Figure 3

![](bbox=[0.31, 0.87, 0.74, 0.9])