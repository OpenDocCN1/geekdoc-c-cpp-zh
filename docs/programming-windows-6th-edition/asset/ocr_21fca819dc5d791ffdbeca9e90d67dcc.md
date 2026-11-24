```
} } }
```

Four statements towards the end of the handler demonstrate the mathematics that separate a Unicode character code between 0x10000 and 0x10FFFF into two 10-bit values to construct leading and trailing surrogates, which in sequence in a string define a single character.

If you’re the type of person who prefers not witnessing how sausage is made, you can replace those four lines with:

```
strChar = Char.ConvertFromUtf32(code);
```

For a 16-bit code, Char.ConvertFromUtf32 returns a string consisting of one character; for codes above 0xFFFF, the string has two characters. Passing the method a surrogate code (0xD800 through 0xDFFF) raises an exception.

The areas that are of most interest in constructing application bar buttons begin at 0xE100 (the private use area used by the Seogoe UI Symbol font) and 0x1F300 (emoji). Here’s the first screen of the emoji characters:

![](bbox=[0.125, 0.425, 0.805, 0.735])

You can specify a character beyond 0xFFFF in XAML like so:

```
<TextBlock FontFamily="Segoe UI Symbol"
FontSize="24"
Text="&#xF1F387;" />
```

That’s the saxophone symbol. The Visual Studio designer will complain upon encountering a five-digit character code, but it will compile the application regardless and Windows 8 will run it.