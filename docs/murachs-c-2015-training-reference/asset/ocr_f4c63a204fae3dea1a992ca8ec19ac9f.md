# How to work with the built-in value types

To start, this chapter shows you how to work with the _built-in data types_ that the .NET Framework provides. As you will see, these consist of value types and reference types.

# The built-in value types

Figure 4-1 summarizes the _value types_ that the .NET Framework provides. To refer to each of these data types, C# provides a keyword. You can use the first eleven data types to store numbers, and you can use the last two data types to store characters and true or false values.

The first eight data types are used to store _integers_, which are numbers that don’t contain decimal places (whole numbers). When you use one of the integer types, you should select an appropriate size. Most of the time, you can use the _int_ type. However, you may need to use the _long_ type if the value is too large for the _int_ type. On the other hand, if you’re working with smaller numbers and you need to save system resources, you can use the _short_ or _byte_ type. If you’re working with positive numbers, you can also use the unsigned versions of these types.

You can use the next three data types to store numbers that contain decimal places. Since the _decimal_ type is more accurate than the _double_ and _float_ types, it’s commonly used for monetary values. If you need to save system resources, however, the double and float types are adequate for most situations.

You can use the _char_ type to store a single character. Since C# supports the two-byte _Unicode character set_, it can store practically any character from any language around the world. As a result, you can use C# to create programs that read and print Greek or Chinese characters. In practice, though, you’ll usually work with the characters that are stored in the older one-byte _ASCII character set_. These characters are the first 256 characters of the Unicode character set.

Last, you can use the _bool_ type to store a true value or false value. This type of value is known as a _Boolean value_.