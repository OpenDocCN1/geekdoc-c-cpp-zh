
```cpp
3;
4: enum CardinalDirections
5: {
6:     North = 25,
7:     South,
8:     East,
9:     West
10: };
11:
12: int main()
13: {
14:     cout << "Displaying directions and their symbolic values" << endl;
15:     cout << "North: " << North << endl;
16:     cout << "South: " << South << endl;
17:     cout << "East: " << East << endl;
18:     cout << "West: " << West << endl;
19:
20:     CardinalDirections windDirection = South;
21:     cout << "Variable windDirection = " << windDirection << endl;
22:
23:     return 0;
24: }
```

## Output

Displaying directions and their symbolic values
North: 25
South: 26
East: 27
West: 28
Variable windDirection = 26

## Analysis

Note that this listing enumerates the four cardinal directions but gives the first direction, North, an initial value of 25 (see Line 6). This automatically ensures that the following constants are assigned values 26, 27, and 28 by the compiler, as demonstrated in the output. In Line 20, you create a variable of type CardinalDirections that is assigned an initial value South. When displayed on the screen in Line 21, the compiler uses the integer value associated with South, which is 26.

## Tip

You might want to take a look at Listings 6.4 and 6.5 in Lesson 6, "Controlling Program Flow." They use enum to enumerate the days of the week contained in the enumeration DaysOfWeek.

## Scoped Enumerations

The enumerated type CardinalDirections is defined as an unscoped enumeration. The compiler lets you convert variables of this type into integers, and therefore the following statement would be valid:

```
int someNumber = South;
```

This flexibility, however, defeats the very purpose of using enumerations. You’re therefore advised to use scoped enumerations instead. Introduced in 2011 as part of C++11, scoped enumerations are declared using the class or struct keyword following enum:

```
enum class CardinalDirections
{
    North, South, East, West
};
```

When declaring a variable of type CardinalDirections, you then use the scope resolution operator :: as follows:

```
CardinalDirections dir = CardinalDirections::South;
```

Scoped enumerations are safer because the compiler ensures strict type safety, which makes the following assignments invalid:

```
int someNumber = CardinalDirections::South; // error
int someNumber = dir; // error
```

As a scoped enumeration, CardinalDirections ensures that variables of its type can only be assigned directly to other variables of the same type:

```
CardinalDirections dir2 = dir; // OK
```

> Tip
> 
> You might want to briefly visit Listing 9.16 in Lesson 9, “Classes and Objects.” It uses the enum class construct in addition to concepts such as the switch-case construct, struct and union, that you will learn about later on.

## Defining Constants by Using #define

First and foremost, don’t use #define if you are writing a program from scratch. The only reason this book explains the definition of constants using #define is to help you understand legacy code that define constants using this format:

```
#define pi 3.14286
```

#define is a preprocessor macro. In the example above, it causes all following mentions of pi to be replaced by 3.14286 for the compiler to process. Note that this is a text replacement (read: non-intelligent replacement) done by the preprocessor. The compiler neither knows nor cares about the actual type of the constant in question.

## Caution

Defining constants using the preprocessor via #define is deprecated and should not be used.

## Keywords You Cannot Use as Variable or Constant Names

Some words are reserved by C++, and you cannot use them as variable names. Keywords have special meaning to the C++ compiler. Keywords include if, while, for, and main. A list of keywords defined by C++ is presented in Table 3.2, as well as in Appendix B, "C++ Keywords." Your compiler might have additional reserved words, typically documented in its manuals.

Table 3.2 Major C++ Keywords and Reserved Words

| Keywords | | | |
|---|---|---|---|
| asm | else | new | this |
| auto | enum | operator | throw |
| bool | explicit | private | true |
| break | export | protected | try |
| case | extern | public | typedef |
| catch | false | register | typeid |
| char | float | reinterpret_cast | typename |
| class | for | return | union |
| const | friend | short | unsigned |
| constexpr | goto | signed | using |
| continue | if | sizeof | virtual |
| default | inline | static | void |
| delete | int | static_cast | volatile |
| do | long | struct | wchar_t |
| double | mutable | switch | while |
| dynamic_cast | namespace | template | |

| Reserved Words | | | |
|---|---|---|---|
| and | bitor | not_eq | xor |
| and_eq | compl | or | xor_eq |
| bitand | not | or_eq | |

| DO | DON'T |
|---|---|
| **DO** give variables descriptive names, even if doing so makes them long.<br>**DO** check whether your team is following certain naming conventions and follow them.<br>**DO** initialize variables: Use list initialization to avoid narrowing conversion errors. | **DON'T** give variables names that are too short or that contain just a character.<br>**DON'T** give variables names that use exotic acronyms known only to you.<br>**DON'T** give variables names that are reserved C++ keywords as they won't compile. |

## Summary

In this lesson, you learned about using memory to store values temporarily in variables and constants. You learned that a variable has a size determined by its type and that the operator `sizeof()` can be used to determine the size of a variable. You got to know different types of variables, such as `bool`, `int`, and so on, and that they are to be used to contain different types of data. The right choice of a variable type is important in effective programming, and the choice of a variable that's too small for the purpose can result in a wrapping error or an overflow situation. You learned about the keyword auto, which you use to let the compiler decide the data type for you on the basis of the initialization value of the variable.

You also learned about the different types of constants and usage of the most important ones among them, using the keywords const, constexpr, and enum.

## Q&A

Q. Why define constants at all if you can use regular variables instead?

A. Constants, especially those declared using the keyword const, give you a way of telling the compiler that the value of a particular variable should be fixed and should not be allowed to change. Consequently, the compiler always ensures that the constant variable is never assigned another value—even if another programmer picks up your work and inadvertently tries to overwrite the value. So, declaring constants where you know the value of a variable should not change is a good programming practice and increases the quality of your application.

Q. Why should I initialize the value of a variable?

A. If you don't initialize, you don't know what the variable contains for a starting value. The starting value is just the contents of the location in the memory that are reserved for the variable. For example, initialization like this:

```
int myFavoriteNumber = 10;
```

writes the initial value of your choosing—in this case 10—to the memory location reserved for the variable myFavoriteNumber as soon as it is created.

Q. Why does C++ give me the option of using short int and int and long int? Why not just always use the integer that can store the highest number?

A. C++ is a programming language that is used to program for a variety of applications, many running on devices with little computing capacity or memory resources. A programmer can often save memory or speed or both by choosing the right kind of variable where high values are not needed. If you are programming on a regular desktop or a high-end smart phone, chances are that the performance gained or memory saved in choosing one integer type over another is going to be insignificant; in some cases there may be no difference.

Q. Why should I avoid using global variables frequently? Isn't it true that they're usable throughout my application, and I can save some time otherwise lost to passing values around functions?

A. Global variables can be read and assigned globally. The latter is the problem as they can be changed globally. Say that you are working on a project with a few other programmers in a team. You have declared your integers and other variables to be global. If any programmer on your team changes the value of your integer inadvertently in code—which even might be a different .CPP file than the one you are using—the reliability of your code is affected. Therefore, you are advised to use global variables as infrequently as possible.

Q. I am using unsigned integers that are supposed to contain only positive integer values
