+   - Hexadecimal literal, 0x7B (starts with 0x)
+   - Binary literal, 0b111011 (starts with 0b)

> **WARNING** Never put a zero, 0, in front of a numerical literal, unless it's an octal literal!

Other examples of literals in C++ include the following:

+   - A floating-point value (such as 3.14f)
+   - A double floating-point value (such as 3.14)
+   - A hexadecimal floating-point literal (such as 0x3.ABCp-10 and 0xB.cp121)
+   - A single character (such as 'a')
+   - A zero-terminated array of characters (such as "character array")

A literal can have a suffix, such as the f in 3.14f, to force a certain type. In this case, 3.14f results in a float, while 3.14 results in a double.

Single quote characters can be used as digit separators in numeric literals. For example:

+   - 23'456'789
+   - 2'3'4'56'789
+   - 0.123'456f

Multiple string literals separated only by whitespace are automatically concatenated into a single string. For example:

```
```cpp
std::println("Hello, "
       "World!");
```
```

is equivalent to:

```
```cpp
std::println("Hello, World!");
```
```

It is also possible to define your own type of literals, which is an advanced feature explained in Chapter 15, “Overloading C++ Operators.”

# # Variables

In C++, variables can be declared just about anywhere in your code and can be used anywhere in the current block below the line where they are declared. Variables can be declared without being given a value. These uninitialized variables generally end up with a semi-random value based on whatever is in memory at that time, and they are therefore the source of countless bugs. Variables in C++ can alternatively be assigned an initial value when they are declared. The code that follows shows both flavors of variable declaration, both using ints, which represent integer values:

```
```cpp
int uninitializedInt;
int initializedInt { 7 };
```
```