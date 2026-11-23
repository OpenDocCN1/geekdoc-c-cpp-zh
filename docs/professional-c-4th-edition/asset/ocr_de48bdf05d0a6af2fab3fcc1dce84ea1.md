This can be simplified a lot with C++17:

```
namespace MyLibraries::Networking::FTP {
    /* ... */
}
```

A `namespace alias` can be used to give a new and possibly shorter name to another namespace. For example: `namespace MyPTP = MyLibraries::Networking::FTP;`

# # Literals

Literals are used to write numbers or strings in your code. C++ supports a number of standard literals. Numbers can be specified with the following literals (the examples in the list represent the same number, 123):

+   - Decimal literal, 123
+   - Octal literal, 0173
+   - Hexadecimal literal, 0x7B
+   - Binary literal, 0b1111011

Other examples of literals in C++ include

+   - A floating-point value (such as 3.14f)
+   - A double floating-point value (such as 3.14)
+   - A single character (such as 'a')
+   - A zero-terminated array of characters (such as "character array")

It is also possible to define your own type of literals, which is an advanced feature explained in Chapter 11.

Digits separators can be used in numeric literals. A digits separator is a single quote character. For example,

+   - 23'456'789
+   - 0.123'456f

C++17 adds support for hexadecimal floating-point literals—for example, 0x3.ABCp-10, 0Xb.cp121.

# # Variables

In C++, `variables` can be declared just about anywhere in your code and can be used anywhere in the current block below the line where they are declared. Variables can be declared without being given a value. These uninitialized variables generally end up with a semi-random value based on whatever is in memory at that time, and are therefore the source of countless bugs. Variables in C++ can alternatively be assigned an initial value when they are declared. The code that follows shows both flavors of variable declaration, both using ints, which represent integer values.

```
int uninitializedInt;
int initializedInt = 7;
cout << uninitializedInt << " is a random value" << endl;
cout << initializedInt << " was assigned an initial value" << endl;
```