![](bbox=[0.21, 0.09, 0.78, 0.23])

Unity 3D diverges a bit from most C# libraries as it doesn't implement all of the different escape sequences that are generally included. For instance, \r is carriage return, as \f that are generally included in other common .NET development environments. The \n, which creates new line sequence, is more commonly known.

In old mechanical type writers, a carriage return is a lever that would both push a roll of paper and add a new line at the same time; hardly something you see around today, unless you're a street poet. Not all of these escape characters work, but there are several others which you'll find useful.

```
print ("\"I wanted quotes!\"");
```

To get double quotes to print in your console, you'll use the "\\" escape sequence. Here's a list of regular escape sequences.

| Escape | Description |
| :--- | :--- |
| \\a | (beep) |
| \\b | Backspace |
| \\f | Formfeed |
| \\n | New line |
| \\r | Carriage return |
| \\t | Tab |
| \\v | Vertical tab |
| \\' | Single quote |
| \\" | Double quote |
| \\\\ | Backslash |
| \\? | Literal question mark |

In addition to these escape sequences, we have additional three types that are used less often but are just as important. C# and Unity 3D will recognize some hexadecimal characters that are accessed with \\x followed by two hexadecimal values. We'll find out more about these hex values and other escape sequences in a later chapter. Using hexadecimals is another way to get the more particular characters often found in other languages.

# 5.13.3 Verbatim Strings: @

In some cases, it's useful to use the @ operator before a string. This tells C# that we're really not interested in formatting or not being able to make modifications to our string, like string s = @"this \nthat";, which would result in the following:

```
this
that
```

The verbatim operator when used with strings—string s = @"this \nthat";—actually just prints out like the following:

```
this \nthat
```