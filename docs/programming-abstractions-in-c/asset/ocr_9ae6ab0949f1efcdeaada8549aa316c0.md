By default, the >> operator skips over whitespace characters before trying to read the input data. If necessary, you can change this behavior by using the `skipws` and `noskipws` manipulators, which appear in the list of input manipulators in Table 4-2. For example, if you execute the lines

```
char ch;
cout << "Enter a single character: ";
cin >> noskipws >> ch;
```

it would be possible to enter a space or tab character in response to the prompt. Had you left out the `noskipws` manipulator, the program would have skipped over the whitespace characters before storing the next input character in `ch`.

Although the extraction operator makes it easy to write simple test programs that read input data from the console, it is not widely used in practice. The primary problem with the `>>` operator is that it offers little support for checking whether user input is valid. Users are notoriously sloppy when entering data into a computer. They make typographical errors, or worse still, fail to understand exactly what input the program requires. Well-designed programs check the user's input to make sure that it is well-formed and that it makes sense in the context.

Unfortunately, the `>>` operator is simply not up to this task, which is the reason behind the existence of the `simpio.h` library introduced at the end of Chapter 1. If you use the facilities provided by this library, the code to read a value from the user shrinks from three lines to one:

```
int limit = getInteger("Enter exponent limit: ");
```

The real advantage, however, is that `getInteger` implements the necessary error checking internally, making it much safer to use as well. You'll have a chance to see how `getInteger` is implemented later in this chapter, after which it won't seem so mysterious.

| Manipulator | Description |
|---|---|
| skipws noskipws | These manipulators control whether the extraction operator skips over whitespace characters before reading a value. If you specify noskipws, the extraction operator treats all characters (including whitespace characters) as part of the input field. You can later use skipws to restore the default behavior. This property is persistent. |
| ws | Reads characters from the input stream until some character appears that is not in the whitespace category. The effect of this manipulator is therefore to skip over any spaces, tabs, and newlines in the input. Unlike skipws and noskipws, which change the behavior of the stream for subsequent input operations, the ws manipulator takes effect immediately. |