Note that the setw() manipulator applies only for the next single output value after its insertion into the stream. Subsequent values will be output in the default manner. You must insert the manipulator into the stream immediately preceding each value that you want to output within a given field width.

Another useful manipulator in the iomanip header is std::setiosflags. One thing it does is to enable you to have the output left-aligned in a given field width instead of right-aligned by default. Here's how you can do that:

```
cout << setw(10) << setiosflags(std::ios::left);
```

std::ios::left is the flag that is set by the manipulator, which causes output to be left-aligned in a field. You can use std::setiosflags to control the appearance of numerical output in other ways by setting other flags, so it is worth exploring.

# # Escape Sequences

When you specify a single character or a character string between double quotes, you specify some characters by special character sequences called escape sequences. They are called escape sequences because they allow characters to be specified that otherwise could not be represented, and they do this by escaping from the default interpretation of the characters. An obvious example of a character you can't include in a string between double quotes or specify as a single character literal is a new-line. Pressing Enter for a newline just moves the cursor to the next line — the character itself won't be entered in the code.

An escape sequence starts with a backslash character, \, and the backslash cues the compiler to interpret the character that follows in a special way. For example, a tab character is written as \t, so the \t is understood by the compiler to represent a tab, and not the letter t. Look at these two statements:

```
cout << endl << "This is output.";
cout << endl << "\tThis is output after a tab.";
```

They will produce these output lines:

```
This is output.
This is output after a tab.
```

The \t in the second statement causes the output to be indented to the first tab position. Instead of using endl, you could use the escape sequence for the newline character, \n, in each string, so you could rewrite the statements as:

```
cout << "\nThis is output.";
cout << "\nThis is output after a tab.";
```

The output is the same, but note that \n is not quite the same as endl. endl will output a newline and flush the stream, while \n will output the newline without flushing the stream. Flushing an output stream causes all data in the stream buffer in memory to be written to the device.

Here are some escape sequences that may be particularly useful: