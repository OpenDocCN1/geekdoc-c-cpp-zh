
The form of the program has an edit box above the buttons, initially holding a simple predefined formatting string acting as a placeholder ('%d - %d - %d'). The first button of the application lets you display a more complex sample format string in the edit box (the code has a simple assignment to the edit text of the format string 'Value %d, Align %d, Fill %4.4d'). The second button lets you apply the format to the predefined values, using the following code:

```
var
  strFmt: string;
  n1, n2, n3: Integer;
begin
  strFmt := Edit1.Text;
  n1 := 8;
  n2 := 16;
  n3 := 256;
  Show (Format ('format string: %s', [strFmt]));
  Show (Format ('Input data: [%d, %d, %d]', [n1, n2, n3]));
  Show (Format ('Output: %s', [Format (strFmt, [n1, n2, n3])]));
  Show (''); // blank line
end;
```

If you display the output first with the initial format string and next with the sample format text (that is if you press the second button, the first, and then the second again), you should get an output like the following:

> Format string: %d - %d - %d
> Input data: [8, 16, 256]
> Output: 8 - 16 - 256
> Format string: Value %d, Align %4d, Fill %4.4d
> Input data: [8, 16, 256]
> Output: Value 8, Align 16, Fill 0256

However the idea behind the program is to edit the format string and experiment with it, to see all of the various available formatting options.

## The Internal Structure of Strings

While you can generally use strings without knowing much about their internals, it is interesting to have a look to the actual data structure behind this data type. In the early days of the Pascal language, strings had a maximum of 255 elements of one byte each and would use the first byte (or zero byte) for storing the string length. A lot of time has passed since those early days, but the concept of having some extra information about the string stored as part of its data remains a specific approach of the Object Pascal language (unlike many languages that derive from C and use the concept of a string terminator).

**note** ShortString is the name of the traditional Pascal string type, a string of one byte characters or AnsiChar limited to 255 characters. The ShortString type is still available in the desktop compilers, but not in the mobile ones. You can represent a similar data structure with a dynamic array of bytes, or TBytes, or a plain static arrays of byte elements.

As I already mentioned, a string variable is nothing but a pointer to a data structure allocated on the heap. Actually, the value stored in the string is not a reference to the beginning of the data structure, but a reference to the first of the characters of the string, with string metadata data available at negative offsets from that location. The in-memory representation of the data of the string type is the following:

| -12 | -10 | -8 | -4 | String reference address |
|---|---|---|---|---|
| Code page | Elem size | Ref count | Length | First char of string |

The first element (counting backwards from the beginning of the string itself) is an Integer with the string length, the second element holds the reference count. Further fields (used on desktop compilers) are the element size in bytes (either 1 or 2 bytes) and the code page for older Ansi-based string types (available on the desktop compilers).

Quite surprisingly, it is possible to access to most of these fields with specific low-level string metadata functions, beside the rather obvious Length function:

```
function StringElementSize(const S: string): word;
function StringCodePage(const S: string): word;
function StringRefCount(const S: string): Longint;
```

As an example, you can create a string and ask for some information about it, as I did in the StringMetaTest application project:

```
var
  str1: string;
begin
  str1 := 'F' + string.Create ('o', 2);
  Show ('Sizeof: ' + sizeof (str1).ToString);
  Show ('Length: ' + str1.Length.ToString);
  Show ('StringElementSize: ' +
    StringElementSize (str1).ToString);
  Show ('StringRefCount: ' +
    StringRefCount (str1).ToString);
  Show ('StringCodePage: ' + StringCodePage (str1).ToString);
  if StringCodePage (str1) = DefaultUnicodeCodePage then
    Show ('Is unicode');
  Show ('Size in bytes: ' +
    (Length (str1) * StringElementSize (str1)).ToString);
  Show ('ByteLength: ' +
    ByteLength (str1).ToString);
```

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

## Looking at Strings in Memory

The ability to look into a string's metadata can be used to better understand how string memory management works, particularly in relationship with the reference counting. For this purpose, I've added some more code to the StringMetaTest application project.

The program has two global strings: MyStr1 and MyStr2. The program assigns a dynamic string to the first of the two variables (for the reason explained earlier in the note) and then assigns the second variable to the first:

```
MyStr1 := string.Create(['H', 'e', 'l', 'l', 'o']);
```

```
MyStr2 := MyStr1;
```

Besides working on the strings, the program shows their internal status, using the following StringStatus function:

```
function StringStatus (const str: string): string;
begin
  Result := 'Addr: ' +
    IntToStr (Integer (Str)) +
    ', Len: ' +
    IntToStr (Length (Str)) +
    ', Ref: ' +
    IntToStr (PInteger (Integer (Str) - 8)^) +
    ', Val: ' + str;
end;
```

It is important in the StringStatus function to pass the string parameter as a const parameter. Passing this parameter by copy will cause the side effect of having one extra reference to the string while the function is being executed. By contrast, passing the parameter via a reference (var) or constant (const) doesn't imply a further reference to the string. In this case I've used a const parameter, as the function is not supposed to modify the string.

To obtain the memory address of the string (useful to determine its actual identity and to see when two different strings refer to the same memory area), I've simply made a hard-coded typecast from the string type to the Integer type. Strings are references-in-practice, they're pointers: Their value holds the actual memory location of the string not the string itself.

The code used for testing what happens to the string is the following:

```
Show ('MyStr1 - ' + stringStatus (MyStr1));
  Show ('MyStr2 - ' + stringStatus (MyStr2));
  MyStr1[1] := 'a';
  Show ('Change 2nd char');
  Show ('MyStr1 - ' + stringStatus (MyStr1));
  Show ('MyStr2 - ' + stringStatus (MyStr2));
```

Initially, you should get two strings with the same content, the same memory location, and a reference count of 2.

```
MyStr1 - Addr: 51837036, Len: 5, Ref: 2, Val: Hello
MyStr2 - Addr: 51837036, Len: 5, Ref: 2, Val: Hello
```

As the application changes the value of one of the two strings (it doesn't matter which one), the memory location of the updated string will change. This is the effect of the copy-on-write technique. This is the second part of the output:

```
Change 2nd char
MyStr1 - Addr: 51848300, Len: 5, Ref: 1, Val: Hallo
MyStr2 - Addr: 51837036, Len: 5, Ref: 1, Val: Hello
```
