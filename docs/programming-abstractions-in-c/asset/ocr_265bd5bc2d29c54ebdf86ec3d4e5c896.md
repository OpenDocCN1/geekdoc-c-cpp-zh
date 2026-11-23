to a particular character. When you type the letter A, the hardware logic built into the keyboard automatically translates that character into the ASCII code 65, which is then sent to the computer. Similarly, when the computer sends the ASCII code 65 to the screen, the letter A appears.

You can write a character constant in C++ by enclosing the character in single quotes. Thus, the constant 'A' represents the internal code of the uppercase letter A. In addition to the standard characters, C++ allows you to write special characters in a multicharacter form beginning with a backslash (\). This form is called an escape sequence. Table 1-3 shows the escape sequences that C++ supports.

# Strings

Characters are most useful when they are collected together into sequential units. In programming, a sequence of characters is called a string. So far, the strings you've seen in the HelloWorld and PowersOfTwo programs have been used simply to display messages on the screen, but they have many more applications than that.

You write string constants in C++ by enclosing the characters contained within the string in double quotes. As with character, C++ uses the escape sequences from Table 1-3 to represent special characters. If two or more string constants appear consecutively in a program, the compiler concatenates them together. The most important implication of this rule is that you can break a long string over several lines so that it doesn't end up running past the right margin of your program.

# TABLE 1-3 Escape sequences

| Escape Sequence | Description |
|---|---|
| \\a | Audible alert (beeps or rings a bell) |
| \\b | Backspace |
| \\f | Formfeed (starts a new page) |
| \\n | Newline (moves to the beginning of the next line) |
| \\r | Return (returns to the beginning of the current line without advancing) |
| \\t | Tab (moves horizontally to the next tab stop) |
| \\v | Vertical tab (moves vertically to the next tab stop) |
| \\0 | Null character (the character whose ASCII code is 0) |
| \\\\ | The character \\ itself |
| \\' | The character ' (requires the backslash only in character constants) |
| \\" | The character " (requires the backslash only in string constants) |
| \\ddd | The character whose ASCII code is the octal number ddd |