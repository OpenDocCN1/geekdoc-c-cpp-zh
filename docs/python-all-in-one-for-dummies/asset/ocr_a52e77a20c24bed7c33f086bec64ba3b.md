don't need to learn these things to use Python or any other language. You would use these only if your actual work (or perhaps homework) requires it. In the next section, you look at some number types commonly used in computer science: binary, octal, and hexadecimal numbers.

# Binary, octal, and hexadecimal numbers

If your work requires dealing with base 2, base 8, or base 16 numbers, you're in luck because Python has symbols for writing these as well as functions for converting among them. Table 1-3 shows the three non-decimal bases and the digits used by each.

| System | Also Called | Digits Used | Symbol | Function |
|---|---|---|---|---|
| Base 2 | Binary | 0,1 | 0b | bin() |
| Base 8 | Octal | 0,1,2,3,4,5,6,7 | 0o | oct() |
| Base 16 | Hexadecimal or hex | 0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F | 0x | hex() |

Most people never have to work with binary, octal, or hexadecimal numbers, so if all of this is giving you the heebie-jeebies, don't sweat it. If you've never heard of them before, chances are you'll never hear of them again after you've completed this section.

> If you want more information about the various numbering systems, you can use your favorite search engine to search for *binary number* or *octal, decimal, or hexadecimal*.

You can use these various functions to convert how the number is displayed at the Python prompt, of course, as well as in any apps you create. At the prompt, just use the `print()` function with the conversion function inside the parentheses and the number you want to convert inside the innermost parentheses. For example, the following displays the hexadecimal equivalent of the number 255:

```
print(hex(255))
```

The result is `0xff`, where the `0x` indicates that the number that follows is expressed in hex, and `ff` is the hexadecimal equivalent of 255.