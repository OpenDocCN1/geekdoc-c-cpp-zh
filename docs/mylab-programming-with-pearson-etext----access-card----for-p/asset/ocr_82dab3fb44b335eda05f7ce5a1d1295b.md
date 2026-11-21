variable. It makes no difference whether there are blanks in the input or not. The program in Display 2.4 will give the same output whether the user types in a blank between initials, as shown in the sample dialogue, or the user types in the two initials without a blank, like so:

```
JB
```

# ## The Type bool

The next language we discuss here is the type `bool`. This type was added to the C++ language by the ISO/ANSI (International Standards Organization/ American National Standards Organization) committee in 1998. Expressions of type `bool` are called **Boolean** after the English mathematician George Boole (1815–1864), who formulated rules for mathematical logic.

Boolean expressions evaluate to one of the two values, `true` or `false`. Boolean expressions are used in branching and looping statements that we study in Section 2.4. We will say more about Boolean expressions and the type `bool` in that section.

# ## Introduction to the Class string

Although C++ lacks a native data type to directly manipulate strings, there is a string class that may be used to process strings in a manner similar to the data types we have seen thus far. The distinction between a class and a native data type is discussed in Chapter 10. Further details about the string class are discussed in Chapter 8.

To use the string class we must first include the string library:

```
#include <string>
```

Your program must also contain the following line of code, normally placed at the start of the file:

```
using namespace std;
```

You declare variables of type string just as you declare variables of types `int` or `double`. For example, the following declares one variable of type string and stores the text "Monday" in it:

```
string day;
day = "Monday";
```

You may use `cin` and `cout` to read data into strings, as shown in Display 2.5. If you place the `*` symbol between two strings, then this operator concatenates the two strings together to create one longer string. For example, the code:

```
string day, day1, day2;
day1 = "Monday";
```