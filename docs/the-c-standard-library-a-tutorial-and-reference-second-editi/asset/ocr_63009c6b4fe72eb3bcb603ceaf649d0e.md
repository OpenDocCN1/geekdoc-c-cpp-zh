```
std::string s = std::move(s1) + std::move(s2); // OK
// s1 and s2 have valid state with unspecified value
return s;
}
```

# 13.2.10 Input/Output Operators

The usual I/O operators are defined for strings:

+   - Operator >> reads a string from an input stream.
+   - Operator << writes a string to an output stream.

These operators behave as they do for ordinary C-strings. In particular, operator >> operates as follows:

+   1. It skips leading whitespaces if the skips flag (see Section 15.7.7, page 789) is set.
+   2. It reads all characters until any of the following happens:
+      - The next character is a whitespace.
+      - The stream is no longer in a good state (for example, due to end-of-file).
+      - The current width() of the stream (see Section 15.7.3, page 781) is greater than 0, and width() characters are read.
+      - max_size() characters are read.
+   3. It sets width() of the stream to 0.

Thus, in general, the input operator reads the next word while skipping leading whitespaces. A whitespace is any character for which isspace(c,strm.getloc()) is true (isspace() is explained in Section 16.4.4, page 895).

The output operator also takes the width() of the stream into consideration. That is, if width() is greater than 0, operator << writes at least width() characters.

Note also that since C++11, operators << and >> are declared to process rvalue references to streams. This, for example, allows you to use temporary string streams (see Section 15.10.2, page 806, for details).

# getline()

The string classes also provide a special convenience function std::getline() for reading line by line: This function reads all characters, including leading whitespaces, until the line delimiter or end-of-file is reached. The line delimiter is extracted but not appended. By default, the line delimiter is the newline character, but you can pass your own “line” delimiter as an optional argument.8 This way, you can read token, separated by any arbitrary character:

```
std::string s;
```

8 You don’t have to qualify getline() with std:: because when calling a function argument dependent lookup (ADL, also known as Koenig lookup) will always consider the namespace where the class of an argument was defined.