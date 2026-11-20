amount of powerful functionality with String class objects, making string processing very easy.

Let's start at the beginning with string creation.

You can create a String object like this:

```
```cpp
System::String^ saying(L"Many hands make light work.");
```
```

The variable saying is a tracking handle that references the String object initialized with the string that appears between parentheses. You must always use a tracking handle to store a reference to a String object. The string literal here is a wide character string because it has the prefix L. If you omit the L prefix, you have a string literal containing 8-bit characters, but the compiler ensures it is converted to a wide-character string.

You can access individual characters in a string by using a subscript, just like an array; the first character in the string has an index value of 0. Here's how you could output the third character in the string saying:

```
```cpp
Console::WriteLine(L"The third character in the string is {0}*, saying[2]);
```
```

Note that you can only retrieve a character from a string using an index value; you cannot update the string in this way. String objects are immutable and therefore cannot be modified.

You can obtain the number of characters in a string by accessing its Length property. You could output the length of saying with this statement:

```
```cpp
Console::WriteLine(L"The string has {0} characters.", saying->Length);
```
```

Because saying is a tracking handle — which, as you know, is a kind of pointer — you must use the -> operator to access the Length property (or any other member of the object). You'll learn more about properties when you get to investigate C++/CLI classes in detail.

# Joining Strings

You can use the + operator to join strings to form a new String object. Here's an example:

```
```cpp
String^ name1(L"Beth");
String^ name2(L"Betty");
String^ name3(name1 + L" and " + name2);
```
```

After executing these statements, name3 contains the string "Beth and Betty". Note how you can use the + operator to join String objects with string literals. You can also join String objects with numerical values or bool values, and have the values converted automatically to a string before the join operation. The following statements illustrate this:

The following statements illustrate this:

```
```cpp
String^ str1(L"Value: ");
String^ str1(str + 2.5);     // Result is new string L"Value: 2.5"
String^ str2(str + 25);      // Result is new string L"Value: 25"
String^ str3(str + true);    // Result is new string L"Value: True"
```
```

You can also join a string and a character, but the result depends on the type of character: