EXAMPLE 2 Consider implementations that use two's-complement representation for integers and eight bits for objects that have type char. In an implementation in which type char has the same range of values as signed char, the integer character constant '\xFF' has the value -1; if type char has the same range of values as unsigned char, the character constant '\xFF' has the value +255.

Commentary
This difference of behavior, involving hexadecimal escape sequences, is often a novice developer's first encounter with the changeable representation of the type char.

EXAMPLE 3 Even if eight bits are used for objects that have type char, the construction '\x123' specifies an integer character constant containing only one character, since a hexadecimal escape sequence is terminated only by a non-hexadecimal character. To specify an integer character constant containing the two characters whose values are '\x12' and '3', the construction '\023' may be used, since an octal escape sequence is terminated after three octal digits. (The value of this two-character integer character constant is implementation-defined.)

Commentary
An example of what is specified in the syntax.

EXAMPLE 4 Even if 12 or more bits are used for objects that have type wchar_t, the construction L'\1234' specifies the implementation-defined value that results from the combination of the values 0123 and '4'.

Commentary
What is meant by "combination of the values" is not defined by the standard. The construction L'\1234' might be treated as equivalent to the wide character constant L'4' (having the Ascii value 0123), or some alternative implementation-defined behavior may occur.

Forward references: common definitions <stddef.h> (7.17), the mbtowc function (7.20.7.2).

# 6.4.5 String literals

```
string-literal:
    " s-char-sequence_opt "
    L' s-char-sequence_opt "
s-char-sequence:
    s-char
    s-char-sequence s-char
s-char:
    any member of the source character set except
    the double-quote ", backslash \\, or new-line character
    escape-sequence
```

Commentary
Escape sequences are part of the syntax of string literals. This means that the consequences called out in footnote 64 also apply to string literals.

C++
In C++ a universal-character-name is not considered to be an escape sequence. It therefore appears on the right side of the s-char rule.

Other Languages
Some languages use the single-quote, ', character to delimit string literals. Character sequences were originally denoted in Fortran using the notation of a character count followed by the letter H (after Herman