# 8.2 THE STANDARD STRING CLASS

> > I try to catch every sentence, every word you and I say, and quickly lock all
> these sentences and words away in my literary storehouse because they might
> come in handy.
> > ANTON CHEKHOV, The Seagull

In Section 8.1, we introduced C strings. These C strings were simply arrays of
characters terminated with the null character '\0'. In order to manipulate
these C strings, you needed to worry about all the details of handling arrays.
For example, when you want to add characters to a C string and there is not
enough room in the array, you must create another array to hold this longer
string of characters. In short, C strings require the programmer to keep track of
all the low-level details of how the C strings are stored in memory. This is a lot
of extra work and a source of programmer errors. The latest ANSI/ISO standard
for C++ specified that C++ must now also have a class string that allows the
programmer to treat strings as a basic data type without needing to worry about
implementation details. In this section we introduce you to this string type.

# Introduction to the Standard Class string

The class string is defined in the library whose name is also <string>, and the
definitions are placed in the std namespace. So, in order to use the class string,
your code must contain the following (or something more or less equivalent):

```
#include <string>
using namespace std;
```

The class string allows you to treat string values and string expressions very
much like values of a simple type. You can use the = operator to assign a value
to a string variable, and you can use the + sign to concatenate two strings. For
example, suppose s1, s2, and s3 are objects of type string and both s1 and
s2 have string values. Then s3 can be set equal to the concatenation of the
string value in s1 followed by the string value in s2 as follows:

+ operator does concatenation

```
s3 = s1 + s2;
```

There is no danger of s3 being too small for its new string value. If the sum
of the lengths of s1 and s2 exceeds the capacity of s3, then more space is
automatically allocated for s3.

As we noted earlier in this chapter, quoted strings are really C strings and
so they are not literally of type string. However, C++ provides automatic type
casting of quoted strings to values of type string. So, you can use quoted strings
as if they were literal values of type string, and we (and most others) will often
refer to quoted strings as if they were values of type string. For example,

```
s3 = "Hello Mom!";
```

sets the value of the string variable s3 to a string object with the same
characters as in the C string "Hello Mom!".