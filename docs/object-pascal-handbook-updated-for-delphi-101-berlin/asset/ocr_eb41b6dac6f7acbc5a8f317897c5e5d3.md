**note** There is a specific reason the program builds the 'Foo' string dynamically rather than assigning a constant, and that is because constant strings have the reference count disabled (or set to -1). In the demo I preferred showing a proper value for the reference count, hence the dynamic string construction.

This program produces output similar to the following when running on Windows:

```
SizeOf: 4
Length: 3
StringElementSize: 2
StringRefCount: 1
StringCodePage: 1200
Is Unicode
Size in bytes: 6
ByteLength: 6
```

The following is the output if you run the same program on Android:

```
SizeOf: 4
Length: 3
StringElementSize: 2
StringRefCount: 1
StringCodePage: 1200
Is Unicode
Size in bytes: 6
ByteLength: 6
```

The code page returned by a UnicodeString is 1200, a number stored in the global variable DefaultUnicodeCodePage. In the code above (and its output) you can clearly notice the difference between the size of a string variable (invariably 4), the logical length, and the physical length in bytes.

This can be obtained by multiplying the size in bytes of each character times the number of characters, or by calling ByteLength. This latter function, however, doesn't support some of the string types of the older desktop compiler.

# Looking at Strings in Memory

The ability to look into a string's metadata can be used to better understand how string memory management works, particularly in relationship with the reference counting. For this purpose, I've added some more code to the StringMetaTest application project.

The program has two global strings: MyStr1 and MyStr2. The program assigns a dynamic string to the first of the two variables (for the reason explained earlier in the note) and then assigns the second variable to the first:

```
MyStr1 := string.Create(['H', 'e', 'l', 'l', 'o']);
```