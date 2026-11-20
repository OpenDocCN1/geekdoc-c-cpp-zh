# Syntax:

```
enum Enum_variable
{
    string_1...i;
    string_2...i;
    .
    .
    .
}
```

In the above syntax, Enum_variable is the name of the enumerator, and string_1 is added with value 0, string_2 is attached value 1, and so on. Since the first member of an enum has the value 0, the value of each successive enum member will be increased by 1. Yet, it is possible to change this default value.

Now, let's consider the below code for the enum. At first, enum with name month is created, and its data members are the name of months like jan, feb, mar, apr, may. With that we print the default integer values of these enums. An explicit cast is required to convert from enum type to an integral type:3

```
// C# program to illustrate the enums
// with their default values
using System;
namespace ConsoleApplication1 {
// making an enumerator 'month'
enum month
```