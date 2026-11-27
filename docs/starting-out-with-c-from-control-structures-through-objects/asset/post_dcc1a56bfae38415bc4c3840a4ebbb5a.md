
## Program 2-29

```
#include <iostream>
using namespace std;int main(){double shares=220.0;
double avgPrice=14.67;cout<<"There were "<<shares
<<" shares sold at $"<<avgPrice<<" per share.\n";
return 0;}
```

### Program Output

There were 220 shares sold at $14.67 per share.

Although the program is syntactically correct (it doesn’t violate any rules of C++), it is very difficult to read. The same program is shown in Program 2-30, written in a more reasonable style.

## Program 2-30

```
// This example is much more readable than Program 2-29.
// #include <iostream>
using namespace std;
int main()
{
	double shares = 220.0;
	double avgPrice = 14.67;
	cout << "There were " << shares << " shares sold at $";
	cout << avgPrice << " per share.\n";
	return 0;
}
```

### Program Output

There were 220 shares sold at $14.67 per share.

Programming style refers to the way source code is visually arranged. Ideally, it is a consistent method of putting spaces and indentions in a program so visual cues are created. These cues quickly tell a programmer important information about a program.

For example, notice in Program 2-30 that inside the function main’s braces each line is indented. It is a common C++ style to indent all the lines inside a set of braces. You will also notice the blank line between the variable definitions and the cout statements. This is intended to visually separate the definitions from the executable statements.

> NOTE: Although you are free to develop your own style, you should adhere to common programming practices. By doing so, you will write programs that visually make sense to other programmers.

Another aspect of programming style is how to handle statements that are too long to fit on one line. Because C++ is a free-flowing language, it is usually possible to spread a statement over several lines. For example, here is a cout statement that uses five lines:

```
cout << "The Fahrenheit temperature is " << fahrenheit << " and the Celsius temperature is " << celsius << endl;
```

This statement will work just as if it were typed on one line. Here is an example of variable definitions treated similarly:

```
int fahrenheit, celsius, kelvin;
```

There are many other issues related to programming style. They will be presented throughout the book.

## If You Plan to Continue in Computer Science: Standard and Prestandard C++

**CONCEPT:** C++ programs written before the language became standardized may appear slightly different from programs written today.

C++ is a standardized programming language, but it hasn't always been. The language has evolved over the years and, as a result, there is a “newer style” and an “older style” of writing C++ code. The newer style is the way programs are written with standard C++, while the older style is the way programs were typically written using prestandard C++. Although the differences between the older and newer styles are subtle, it is important that you recognize them. When you go to work as a computer science professional, it is likely that you will see programs written in the older style. It is also possible that your workplace’s programming tools only support the older conventions, and you may need to write programs using the older style.

### Older Style Header Files

In older style C++, all header files end with the “.h” extension. For example, in a pre-standard C++ program the statement that includes the iostream.h header file is written as:

```
#include <iostream.h>
```

### Absence of using namespace std;

Another difference between the newer and older styles is that older style programs typically do not use the using namespace std; statement. In fact, some older compilers do not support namespaces at all, and will produce an error message if a program has that statement.

## Using #define Directives Instead of const Definitions

The older C-style method of creating named constants is with the #define preprocessor directive. Although it is preferable to use the const modifier, there are programs with the #define directive still in use. In addition, Chapter 13 teaches other uses of the #define directive, so it is important to understand.

Let's look at an example. Program 2-31 is a modified version of Program 2-27. Instead of using const definitions, this program uses #define directives to create the PI and DIAMETER named constants.

```
Program 2-31

1 // This program calculates the circumference of a circle.
2 #include <iostream>
3 using namespace std;
4
5 #define PI 3.14159
6 #define DIAMETER 10.0
7
8 int main()
9 {
10    // Variable to hold the circumference
11    double circumference;
12
13    // Calculate the circumference.
14    circumference = PI * DIAMETER;
15
16    // Display the circumference.
17    cout << "The circumference is: " << circumference << endl;
18    return 0;
19 }
```

```
Program Output

The circumference is: 31.4159
```

Remember, the preprocessor scans your program before it is compiled. It looks for directives, which are lines that begin with the # symbol. Preprocessor directives cause your source code to be modified prior to being compiled. The #define directives in lines 5 and 6 read:

```
#define PI 3.14159
#define DIAMETER 10.0
```

These two directives create the named constants PI and DIAMETER, and specify their values. Anytime PI is used in the program, it will be replaced by the value 3.14159. Likewise, anytime DIAMETER is used in the program, it will be replaced by the value 10.0. So, Line 14, which reads

```
circumference = PI * DIAMETER;
```

will be modified by the preprocessor to read

```
circumference = 3.14159 * 10.0;
```

It is important to realize the difference between const definitions and constants created with the #define directive. Constants that are created with the const key word exist in memory just like variables. They have a data type and a specific storage location in memory. They are like regular variables in every way except that you cannot change their value while the program is running. Constants created with the #define directive, however, are not variables at all, but text substitutions. Each occurrence of the named constant in your source code is removed and the value of the constant is written in its place.

Be careful not to put a semicolon at the end of a #define directive. The semicolon will actually become part of the constant's value. For example, if the #define directives in lines 5 and 6 of Program 2-31 had been written like this:

```
#define PI 3.14159;      // ERROR!
#define DIAMETER 10.0;   // ERROR!
```

the mathematical statement in line 14

```
circumference = PI * DIAMETER;
```

would have been modified to read:

```
circumference = 3.14159; * 10.0;
```

Because of the semicolons that were written at the end of the #define directives, the preprocessor would have created a syntax error in line 14 and the compiler would have given an error message when trying to process this statement.

> NOTE: #define directives are intended for the preprocessor; C++ statements are intended for the compiler. The preprocessor does not look for semicolons to terminate directives.

## Review Questions and Exercises

### Short Answer

- 1. How many operands does each of the following types of operators require?
  - _______ Unary
  - _______ Binary
  - _______ Ternary

- 2. How may the float variables temp, weight, and age be defined in one statement?

- 3. How may the int variables months, days, and years be defined in one statement, with months initialized to 2 and years initialized to 3?

- 4. Write assignment statements that perform the following operations with the variables a, b, and c.
  - A) Adds 2 to a and stores the result in b.
  - B) Multiplies b times 4 and stores the result in a.
  - C) Divides a by 3.14 and stores the result in b.
  - D) Subtracts 8 from b and stores the result in a.
  - E) Stores the value 27 in a.
  - F) Stores the character 'K' in c.
  - G) Stores the ASCII code for 'B' in c.
