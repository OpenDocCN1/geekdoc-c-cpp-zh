```
10:     USHORT length = 10;
11:     // create an unsigned short initialized with the
12:     // result of multiplying width by length
13:     USHORT area = width * length;
14:
15:     std::cout << "Width: " << width << "\n";
16:     std::cout << "Length: " << length << "\n";
17:     std::cout << "Area: " << area << "\n";
18:
19:     return 0;
20: }
```

This program has the same output as Rectangle: the values of width (5), length (10), and area (50).

On line 6, the USHORT typedef is created as a shortcut for unsigned short. A type definition substitutes the underlying definition unsigned short wherever the shortcut USHORT is used.

During Hour 8, “Creating Basic Classes,” you learn how to create new types in C++. This is a different from creating type definitions.

> Some compilers will warn that in the Rectangle2 program a “conversion may lose significant digits.” This occurs because the product of the two USHORTs on line 14 might be larger than an unsigned short integer can hold. For this program, you can safely ignore the warning.

# Constants

A constant, like a variable, is a memory location where a value can be stored. Unlike variables, constants never change in value. You must initialize a constant when it is created. C++ has two types of constants: literal and symbolic.

A literal constant is a value typed directly into your program wherever it is needed. For example, consider the following statement:

```
long width = 5;
```

This statement assigns the integer variable width the value 5. The 5 in the statement is a literal constant. You can’t assign a value to 5, and its value can’t be changed.

The values true and false, which are stored in bool variables, also are literal constants.

A symbolic constant is a constant represented by a name, just like a variable. The const keyword precedes the type, name, and initialization. Here’s a statement that sets the point reward for killing a zombie:

```
const int KILL_BONUS = 5000;
```