```
char ch('Z');
wchar_t wch(L'Z');
String^ str4(str + ch);          // Result is new string L"Value: 90"
String^ str5(str + wch);         // Result is new string L"Value: Z"
```

The comments show the results of the operations. A character of type char is treated as a numerical value, so you get the character code value joined to the string. The wchar_t character is of the same type as the characters in the String object (type Char), so the character is appended to the string.

Don't forget that String objects are immutable; once created, they cannot be changed. This means that all operations that apparently modify String objects always result in new String objects being created.

The String class also defines a Join() function that you use when you want to join a series of strings stored in an array into a single string with separators between the original strings. Here's how you could join names together in a single string with the names separated by commas:

```
array<String^>^ names = { L"Jill", L"Ted", L"Mary", L"Eve", L"Bill" };
String^ separator = L", ";
String^ joined = String::Join(separator, names);
```

After executing these statements, joined references the string L"Jill, Ted, Mary, Eve, Bill". The separator string has been inserted between each of the original strings in the names array. Of course, the separator string can be anything you like — it could be L" and ", for example, which results in the string L"Jill and Ted and Mary and Eve and Bill".

Let's try a full example of working with String objects.

# TRY IT OUT Working with Strings

Suppose you have an array of integer values that you want to output aligned in columns. You want the values aligned, but you want the columns to be just sufficiently wide to accommodate the largest value in the array with a space between columns. This program does that.

![](bbox=[0.1, 0.65, 0.15, 0.72])

```
// Ex4_18.cpp : main project file.
// Creating a custom format string
#include "stdafx.h"
using namespace System;
int main(array<System::String ^> ^args)
{
array<int>^ values = { 2, 456, 23, -46, 34211, 456, 5609, 112098,
234, -76504, 341, 6788, -909121, 99, 10};
String^ formatStr1(L"{0,}");      // 1st half of format string
String^ formatStr2(L"}^");        // 2nd half of format string
```