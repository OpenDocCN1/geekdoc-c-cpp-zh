# Program 2-8 (continued)

```
9 number = 5;
10 cout << "The value in number is " << "number" << endl;
11 return 0;
12 }
```

# Program Output

The value in number is number

When double quotation marks are placed around the word number it becomes a string literal, and is no longer a variable name. When string literals are sent to cout they are printed exactly as they appear inside the quotation marks. You've probably noticed by now that the endl stream manipulator has no quotation marks around it, for the same reason.

# Sometimes a Number Isn't a Number

As shown in Program 2-8, just placing quotation marks around a variable name changes the program's results. In fact, placing double quotation marks around anything that is not intended to be a string literal will create an error of some type. For example, in Program 2-8 the number 5 was assigned to the variable number. It would have been incorrect to perform the assignment this way:

```
number = "5";
```

In this line, 5 is no longer an integer, but a string literal. Because number was defined as an integer variable, you can only store integers in it. The integer 5 and the string literal "5" are not the same thing.

The fact that numbers can be represented as strings frequently confuses students who are new to programming. Just remember that strings are intended for read. They are to be printed on computer screens or paper. Numbers, however, are intended primarily for mathematical operations. You cannot perform math on strings. Before numbers can be displayed on the screen, they must first be converted to strings. (Fortunately, cout handles the conversion automatically when you send a number to it.)

# Literals

A variable is called a “variable” because its value may be changed. A literal, on the other hand, is a value that does not change during the program’s execution. Program 2-9 contains both literals and a variable.

# Program 2-9

```
1 // This program has literals and a variable.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
```