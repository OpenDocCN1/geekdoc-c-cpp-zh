
I'll be discussing the relational operators in the next chapter. For now, these operators compare two operands and result in a value of type `bool`. This allows you to use expressions such as `card == Face::Eight`, which will result in the value `true` if `card` is equal to `Face::Eight`.

## Using Enumerators as Flags

It is possible to use an enumeration in quite a different way from what you have seen up to now. You can define an enumeration such that the enumeration constants represent **flags** or **status bits** for something. Most hardware storage devices use status bits to indicate the status of the device before or after an I/O operation, for example, and you can also use status bits or flags in your programs to record events of one kind or another.

Defining an enumeration to represent flags involves using an attribute. Attributes are additional information that you add to program statements to instruct the compiler to modify the code in some way or to insert code. This is rather an advanced topic for this book so I won't discuss attributes in general, but I'll make an exception in this case. Here's an example of an enum defining flags:

```
[Flags] enum class FlagBits{ Ready = 1, ReadMode = 2, WriteMode = 4,
 EOF = 8, Disabled = 16 };
```

The `[Flags]` part of this statement is the attribute and it tells the compiler that the enumeration constants are single bit values; note the choice of explicit values for the constants. It also tells the compiler to treat a variable of type `FlagBits` as a collection of flag bits rather than a single value, for example:

```
FlagBits status = FlagBits::Ready | FlagBits::ReadMode | FlagBits::EOF;
```

The `status` variable will have the value,

```
0000 0000 0000 0000 0000 0000 0000 1011
```

with bits set to 1 corresponding to the enumeration constants that have been OR-ed together. This corresponds to the decimal value 11. If you now output the value of `status` with the following statement:

```
Console::WriteLine(L"Current status: {0}", status);
```

the output will be:

```
Current status: Ready, ReadMode, EOF
```

The conversion of the value of `status` to a string is not considering status as an integer value, but as a collection of bits, and the output is the names of the flags that have been set in the variable separated by commas.

To reset one of the bits in a `FlagBits` variable, you use the bitwise operators. Here's how you could switch off the `Ready` bit in `status`:

```
status = status & ~FlagBits::Ready;
```

The expression ~FlagBits::Ready results in a value with all bits set to 1 except the bit corresponding to FlagBits::Ready. When you AND this with status, only the FlagBits::Ready bit in status will be set to 0; all other bits in status will be left at their original setting.

Note that the bitwise operators are not defined for enum values so you cannot write:

```
status &= ~FlagBits::Ready; // Wrong! Will not compile.
```

## Native Enumerations in a C++/CLI Program

You can use the same syntax as native C++ enumerations in a C++/CLI program, and they will behave the same way as they do in a native C++ program. The syntax for native C++ enums is extended in a C++/CLI program to allow you to specify the type for the enumeration constants explicitly. I recommend that you stick to C++/CLI enums in your CLR programs, unless you have a good reason to do otherwise.

## DISCOVERING C++/CLI TYPES

The native typeid operator does not work with CLR reference types. However, C++/CLI has its own mechanism for discovering the type of an expression. For variables x and y, the expression (x*y).GetType() will produce an object of type System::Type that encapsulates the type of an expression. This will automatically be converted to a System::String object when you output it. For example:

```
int x = 0;
double y = 2.0;
Console::WriteLine(L"Type of x*y is {0}", (x*y).GetType());
```

Executing this fragment will result in the following output:

Type of x*y is System.Double

Of course, you could use the native typeid operator with the variables x and y and get a type_info object, but because C++/CLI represents a type as a System::Type object, I recommend that you stick to using GetType().

C++/CLI also has its own version of typeid that you can only apply to a single variable or a type name. You can write x::typeid to get the System::Type object encapsulating the type of x. You can also write String::typeid to get the System::Type object for System::String.

## SUMMARY

This chapter covered the basics of computation in C++. You have learned about all the elementary types of data provided for in the language, and all the operators that manipulate these types directly.

Although I have discussed all the fundamental types, don't be misled into thinking that's all there is. There are more complex types based on the basic set, as you'll see, and eventually, you will be creating original types of your own.

You can adopt the following coding strategies when writing a C++/CLI program:

- You should use the fundamental type names for variables, but keep in mind that they are really synonyms for the value class type names in a C++/CLI program. The significance of this will be more apparent when you learn more about classes.
- You should use safe_cast and not static_cast in your C++/CLI code. The difference will be much more important in the context of casting class objects, but if you get into the habit of using safe_cast, you generally can be sure you will avoid problems.
- You should use enum class to declare enumeration types in C++/CLI.
- To get the System::Type object for the type of an expression or variable, use GetType().

## EXERCISES

- 1. Write an ISO/IEC C++ program that asks the user to enter a number and then print it out, using an integer as a local variable.

- 2. Write a program that reads an integer value from the keyboard into a variable of type int, and uses one of the bitwise operators (i.e. not the % operator) to determine the positive remainder when divided by 8. For example, 29 = (3x8)+5 and –14 = (–2x8)+2 have positive remainder 5 and 2, respectively, when divided by 8.

- 3. Fully parenthesize the following expressions, in order to show the precedence and associativity:
  - 1 + 2 + 3 + 4
  - 16 * 4 / 2 * 3
  - a > b? a: c > d? e: f
  - a & b && c & d

- 4. Create a program that will calculate the aspect ratio of your computer screen, given the width and height in pixels, using the following statements:

```
int width = 1280;
int height = 1024;
double aspect = width / height;
```

When you output the result, what answer will you get? Is it satisfactory — and if not, how could you modify the code, without adding any more variables?

- 5. (Advanced) Without running it, can you work out what value the following code is going to output, and why?

```
unsigned s = 555;
int i = (s >> 4) & ~(-0 << 3);
cout << i;
```

- 6. Write a C++/CLI console program that uses an enumeration to identify months in the year, with the values associated with the months running from 1 to 12. The program should output each enumeration constant and its underlying value.

- 7. Write a C++/CLI program that will calculate the areas of three rooms to the nearest number of whole square feet that have the following dimensions in feet:

Room1: 10.5 by 17.6 Room2: 12.7 by 18.9 Room3: 16.3 by 15.4

The program should also calculate and output the average area of the three rooms and the total area; in each case, the result should be to the nearest whole number of square feet.

## WHAT YOU LEARNED IN THIS CHAPTER

| TOPIC | CONCEPT |
| :--- | :--- |
| The `main()` function | A program in C++ consists of at least one function called `main()`. |
| The function body | The executable part of a function is made up of statements contained between braces. |
| Statements | A statement in C++ is terminated by a semicolon. |
| Names | Named objects in C++, such as variables or functions, can have names that consist of a sequence of letters and digits, the first of which is a letter, and where an underscore is considered to be a letter. Uppercase and lowercase letters are distinguished. |
| Reserved words | All the objects, such as variables, that you name in your program must not have a name that coincides with any of the reserved words in C++. |
| Fundamental types | All constants and variables in C++ are of a given type. The fundamental types in ISO/IEC C++ are char, signed char, unsigned char, wchar_t, short, unsigned short, int, unsigned int, long, unsigned long, long long, unsigned long long, bool, float, double, and long double. |
| Declarations | The name and type of a variable is defined in a declaration statement ending with a semicolon. Variables may also be given initial values in a declaration. |
| The `const` modifier | You can protect the value of a variable of a basic type by using the modifier `const`. This will prevent direct modification of the variable within the program and give you compiler errors everywhere that a constant's value is altered. |
| Automatic variables | By default, a variable is automatic, which means that it exists only from the point at which it is declared to the end of the scope in which it is defined, indicated by the corresponding closing brace after its declaration. |
| `static` variables | A variable may be declared as `static`, in which case, it continues to exist for the life of the program. It can be accessed only within the scope in which it was defined. |
| Global variables | Variables can be declared outside of all blocks within a program, in which case, they have global namespace scope. Variables with global namespace scope are accessible throughout a program, except where a local variable exists with the same name as the global variable. Even then, they can still be reached by using the scope resolution operator. |
| Namespaces | A namespace defines a scope where each of the names declared within it is qualified by the namespace name. Referring to names from outside a namespace requires the names to be qualified. |
