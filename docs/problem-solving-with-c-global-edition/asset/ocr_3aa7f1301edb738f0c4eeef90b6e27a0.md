When you use cin to read input into a string variable, the computer only reads until it encounters a whitespace character. Whitespace characters are all the characters that are displayed as blank spaces on the screen, including the blank or space character, the tab character, and the new-line character ‘\n’. This means that you cannot input a string that contains spaces. This may sometimes cause errors, as indicated in Display 2.5, Sample Dialogue 2. In this case, the user intends to enter “Mr. Bojangles” as the name of the pet, but the string is only read up to “Mr.” since the next character is a space. The “Bojangles” string is ignored by this program but would be read next if there was another cin statement. Chapter 8 describes a technique to input a string that may include spaces.

# ## Type Compatibilities

As a general rule, you cannot store a value of one type in a variable of another type. For example, most compilers will object to the following:

```
int int_variable;
int_variable = 2.99;
```

The problem is a type mismatch. The constant 2.99 is of type double and the variable int_variable is of type int. Unfortunately, not all compilers will react the same way to the above assignment statement. Some will issue an error message, some will give only a warning message, and some compilers will not object at all. But even if the compiler does allow you to use this assignment, it will probably give int_variable the int value 2, not the value 3. Since you cannot count on your compiler accepting this assignment, you should not assign a double value to a variable of type int.

The same problem arises if you use a variable of type double instead of the constant 2.99. Most compilers will also object to the following:

```
int int_variable;
double double_variable;
double_variable = 2.00;
int_variable = double_variable;
```

The fact that the value 2.00 “comes out even” makes no difference. The value 2.00 is of type double, not of type int. As you will see shortly, you can replace 2.00 with 2 in the preceding assignment to the variable double_variable, but even that is not enough to make the assignment acceptable. The variables int_variable and double_variable are of different types, and that is the cause of the problem.

Even if the compiler will allow you to mix types in an assignment statement, in most cases you should not. Doing so makes your program less portable, and it can be confusing. For example, if your compiler lets you assign 2.99 to a variable of type int, the variable will receive the value 2,