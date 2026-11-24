To accommodate control characters, C++ provides a second form of char constant: the escape sequence. An escape sequence is one or more characters preceded by a backslash (\\), for example, the escape sequence \n represents the newline character. Here is the complete description of the two forms of char constant in C++:

+   1. A single printable character—except an apostrophe (') or backslash (\\)—enclosed by apostrophes.

+   2. One of the following escape sequences, enclosed by apostrophes:

+   \n Newline
+   \t Horizontal tab
+   \v Vertical tab
+   \b Backspace
+   \r Carriage return
+   \f Form feed
+   \a Alert (a bell or beep sound)\\\\
+   \\ Backslash
+   \' Single quote (apostrophe)
+   \" Double quote (quotation mark)
+   \0 Null character (all 0 bits)
+   \ddd Octal equivalent (one, two, or three octal digits specifying the integer value of the desired character)
+   \xdd Hexadecimal equivalent (one or more hexadecimal digits specifying the integer value of the desired character)

Even though an escape sequence is written as two or more characters, each escape sequence represents a single character in the character set. The alert character (\a) is the same as what is called the BEL character in ASCII. On old mechanical printers, it actually rang a bell. These days, it causes the terminal program to make a beeping sound. You can output the alert character like this:

```
cout << '\a';
```

In the list of escape sequences above, the entries labeled Octal equivalent and Hexadecimal equivalent let you refer to any character in your machine's character set by specifying its integer value in either octal (base-8) or hexadecimal (base-16). The reason for using these seemingly strange number bases is that, being powers of two, they translate more directly into binary.

Note that you can use an escape sequence within a string just as you can use any printable character within a string. The statement

```
cout << "\aWhoops!\n";
```

beeps the beeper, displays Whoops!, and terminates the output line. The statement

```
cout << "She said \"Hi!\"";
```

outputs

```
She said "Hi!"
```

and does not terminate the output line.