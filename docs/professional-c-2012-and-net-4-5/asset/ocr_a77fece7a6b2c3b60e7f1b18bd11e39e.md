and IFormattable. By implementing these interfaces on your own classes, you can define your own formatting sequences so that Console.WriteLine() and similar classes display the values of your classes in whatever way you specify.

**Regular expressions** — .NET also offers very sophisticated classes that deal with cases in which you need to identify or extract substrings that satisfy certain fairly sophisticated criteria; for example, finding all occurrences within a string where a character or set of characters is repeated; finding all words that begin with “s” and contain at least one “n”; or strings that adhere to an employee ID or a social security number construction. Although you can write methods to perform this kind of processing using the String class, writing such methods is cumbersome. Instead, some classes, specifically those from System.Text.RegularExpressions, are designed to perform this kind of processing.

# EXAMINING SYSTEM.STRING

Before digging into the other string classes, this section briefly reviews some of the available methods in the String class itself.

System.String is a class specifically designed to store a string and allow a large number of operations on the string. In addition, due to the importance of this data type, C# has its own keyword and associated syntax to make it particularly easy to manipulate strings using this class.

You can concatenate strings using operator overloads:

```
string message1 = "Hello"; // returns "Hello"
message1 += " There"; // returns "Hello There"
string message2 = message1 + "!"; // returns "Hello There!"
```

C# also allows extraction of a particular character using an indexer-like syntax:

```
string message = "Hello";
char char4 = message[4]; // returns 'o'. Note the string is zero-indexed
```

This enables you to perform such common tasks as replacing characters, removing whitespace, and changing case. The following table introduces the key methods.

| METHOD | DESCRIPTION |
| :--- | :--- |
| Compare | Compares the contents of strings, taking into account the culture (locale) in assessing equivalence between certain characters. |
| CompareOrdinal | Same as Compare but doesn't take culture into account. |
| Concat | Combines separate string instances into a single instance. |
| CopyTo | Copies a specific number of characters from the selected index to an entirely new instance of an array. |
| Format | Formats a string containing various values and specifiers for how each value should be formatted. |
| IndexOf | Locates the first occurrence of a given substring or character in the string. |
| IndexOfAny | Locates the first occurrence of any one of a set of characters in a string. |
| Insert | Inserts a string instance into another string instance at a specified index. |
| Join | Builds a new string by combining an array of strings. |
| LastIndexOf | Same as IndexOf but finds the last occurrence. |
| LastIndexOfAny | Same as IndexOf Any but finds the last occurrence. |