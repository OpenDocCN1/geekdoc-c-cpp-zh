**iscntrl (ch)**
Argument: A char value ch
Function return value: An int value that is
- nonzero (true), if ch is a control character (in ASCII, a character with the value 0-31 or 127)
- 0 (false), otherwise

**isdigit (ch)**
Argument: A char value ch
Function return value: An int value that is
- nonzero (true), if ch is a digit character ('0'-'9')
- 0 (false), otherwise

**isgraph (ch)**
Argument: A char value ch
Function return value: An int value that is
- nonzero (true), if ch is a nonblank printable character (in ASCII, '!' through '~')
- 0 (false), otherwise

**islower (ch)**
Argument: A char value ch
Function return value: An int value that is
- nonzero (true), if ch is a lowercase letter ('a'-'z')
- 0 (false), otherwise

**isprint (ch)**
Argument: A char value ch
Function return value: An int value that is
- nonzero (true), if ch is a printable character, including the blank (in ASCII, ' ' through '~')
- 0 (false), otherwise

**ispunct (ch)**
Argument: A char value ch
Function return value: An int value that is
- nonzero (true), if ch is a punctuation character (equivalent to isgraph(ch) && !isalnum(ch))
- 0 (false), otherwise

**isspace (ch)**
Argument: A char value ch
Function return value: An int value that is
- nonzero (true), if ch is a whitespace character (blank, newline, tab, carriage return, form feed)
- 0 (false), otherwise

**isupper (ch)**
Argument: A char value ch
Function return value: An int value that is
- nonzero (true), if ch is an uppercase letter ('A'-'Z')
- 0 (false), otherwise