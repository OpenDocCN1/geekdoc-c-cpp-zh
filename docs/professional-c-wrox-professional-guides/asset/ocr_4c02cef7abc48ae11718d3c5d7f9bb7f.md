The \r-char-sequence is the actual raw string. The preceding example can be modified to use a raw string literal as follows:

```
string str = R~"(Line 1
line \"2\" \t (and)
end ~";
```

Code snippet from RawStringLiteral\RawStringLiteral.cpp

In this example, the delimiter sequence is a single ~ character, which means the raw string literal has to start with R~“( and end with )„~”. As mentioned before, the delimiter is optional, so the following code is equivalent:

```
string str = R*"(Line 1
line \"2\" \t (and)
end *";
```

Code snippet from RawStringLiteral\RawStringLiteral.cpp

If you write str to the console the output will be:

```
Line 1
line \"2\" \t (and)
end
```

With the raw string literal you do not need to escape quotes in the middle of the string and the \t escape character is not replaced with an actual tab character but is taken literally.

You might wonder what the point is of the optional delimiter sequence. It is required for strings that have a character sequence in the middle of the string that could be interpreted as the end of the raw string. For example, the following string is not valid because it contains the )” in the middle of the string, which is interpreted by the compiler as the end of the string:

```
string str = R*"(The characters )" are embedded in this string)";
```

If you want the preceding string, you need to use a unique delimiter character, for example:

```
string str = R~"(The characters )" are embedded in this string)~";
```

Raw string literals will make life much easier for working with database querying strings, regular expressions, and so on. Regular expressions are discussed later in this chapter.

# LOCALIZATION

When you’re learning how to program in C or C++, it’s useful to think of a character as equivalent to a byte and to treat all characters as members of the ASCII character set (American Standard Code for Information Interchange). ASCII is a 7-bit set usually stored in an 8-bit char type. In reality,