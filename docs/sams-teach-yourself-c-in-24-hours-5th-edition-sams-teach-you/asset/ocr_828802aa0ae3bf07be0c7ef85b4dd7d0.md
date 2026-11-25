```
16:     double area = getPi() * (radius * radius);
17:
18:     std::cout << "\nCircle's area: " << area << "\n";
19:
20:     return 0;
21: }
```

Here's sample output for the program for a radius of 11:

Enter the radius of the circle: 11
Circle's area: 380.286

C++ does not have a keyword for the value PI. A reasonable approximation of its value suitable for some uses is to divide 22 by 7. When stored as a double in C++ it equals 3.14286, the value of PI rounded to five places.

The Circle program calculates 22 / 7 as a constant expression. The function can do this because it contains only one statement, the return expression, and only includes literals, constants, or constant expressions.

> The constexpr keyword is not supported in Microsoft Visual Studio 10, so you can't take advantage of the new feature if you're doing C++ programming in that development environment. It should be available in the next version.

# Auto-Typed Variables

One of the first things you learned about variables in C++ is that the size of built-in data types such as long and double can be different on different implementations.

The sizeof() function tells you how many bytes a type occupies:

```
std::cout << "Integers require " << sizeof(int) << " bytes."
```

The new auto keyword in C++0x enables a type to be inferred based on the value that's initially assigned to it. The compiler figures out the proper data type.

Here's an example:

```
auto index = 3;
auto gpa = 2.25F;
auto rate = 500 / 3.0;
```

These statements create an index variable that holds an int value, a gpa variable that holds a float and a rate variable that holds a double. The literal assigned to the variables at initialization determines the type of the variable.