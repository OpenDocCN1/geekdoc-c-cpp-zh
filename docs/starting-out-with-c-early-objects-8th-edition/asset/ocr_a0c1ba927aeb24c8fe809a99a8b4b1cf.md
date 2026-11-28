Escape sequences give you the ability to exercise greater control over the way information is output by your program. Table 2-2 lists a few of them.

# Table 2-2 Common Escape Sequences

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

A common mistake made by beginning C++ students is to use a forward slash (/) instead of a back slash (\\ ) when trying to write an escape sequence. This will not work. For example, look at the following line of code.

```
cout << "Four score/nAnd seven/nYears ago./n"; // Error!
```

Because the programmer accidentally wrote /n instead of \\n, cout will simply display the /n characters on the screen, rather than starting a new line of output. This code will create the following output:

```
Four score/nAnd seven/nYears ago./n
```

Another common mistake is to forget to put the \\n inside quotation marks. For example, the following code will not compile.

```
cout << "Good" << \\n; // Error!
cout << "Morning" << \\n; // This code will not compile.
```

We can correct the code by placing the \\n sequences inside the string literals, as shown here:

```
cout << "Good\\n"; // This will work.
cout << "Morning\\n";
```

It is important not to confuse the backslash (\\ ) with the forward slash (/). An escape sequence must start with a backslash, be placed inside quotation marks, and have no spaces between the backslash and the control character.

When you type an escape sequence in a string, you type two characters (a backslash followed by another character). However, an escape sequence is stored in memory as a single character. For example, consider the following string literal:

```
"One\\nTwo\\nThree\\n"
```