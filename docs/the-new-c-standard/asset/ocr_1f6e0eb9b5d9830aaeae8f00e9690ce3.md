# C90

> If any other escape sequence is encountered, the behavior is undefined.

# C++

There is no equivalent sentence in the C++ Standard. However, this footnote is intended to explicitly spell out what the C syntax specifies. The C++ syntax specification is identical, but the implications have not been explicitly called out.

# Common Implementations

Most C90 translators do not issue a diagnostic for this violation of syntax. They treat all characters between matching single-quotes as forming an acceptable character constant.

# Coding Guidelines

There is existing practice that treats a backslash followed by another character as being just that character (except for the special cases described previously). The amount of source that contains this usage is unknown. Removing the unnecessary backslash is straight-forward for human-written code, but could be almost impossible for automatically generated code (access to the source of the generator is not always easy to obtain). Customer demand will ensure that translators continue to have an option to support existing practice.

881 See “future language directions” (6.11.4).

# Constraints

# 882

The value of an octal or hexadecimal escape sequence shall be in the range of representable values for the type unsigned char for an integer character constant, or the unsigned type corresponding to wchar_t for a wide character constant.

escape sequence value within range

# Commentary

A character can be represented in an object of type char, and all members of the basic source character set are required to be represented using positive values. This constraint can be thought of as corresponding to the general constraint given for constants being representable within their type. (Although integer character constants have type int they are generally treated as having a character type.)

char member of basic source character set positive value char object represented in its type

# C++

> The value of a character literal is implementation-defined if it falls outside of the implementation-defined range defined for char (for ordinary literals) or wchar_t (for wide literals).

The wording in the C++ Standard applies to the entire character literal, not to just a single character within it (the C case). In practice this makes no difference because C++ does not provide the option available to C implementations of allowing more than one character in an integer character constant.

The range of values that can be represented in the type char may be a subset of those representable in the type unsigned char. In some cases defined behavior in C becomes implementation-defined behavior in C++.

```
1 char *p = "\x800"; /* does not affect the conformance status of the program */
2 // if CHAR_MAX is 127, behavior is implementation-defined
```

In C a value outside of the representable range causes a diagnostic to be issued. The C++ behavior is implementation-defined in this case. Source developed using a C++ translator may need to be modified before it is acceptable to a C translator.