# # Sometimes a Number Isn't a Number

As shown in Programs 2-7 and 2-8, placing quotation marks around one or more words makes them a string literal. When string literals are sent to cout, they are printed exactly as they appear inside the quotation marks. You've probably noticed by now that the endl stream manipulator is written with no quotation marks around it. If we put the following line in a program, it would print out the word endl, rather than cause subsequent output to begin on a new line.

```
cout << "endl"; // Wrong!
```

In fact, placing double quotation marks around anything that is not intended to be a string will create an error of some type.

For example, on line 9 of Program 2-8 the integer literal 20 was used to assign the value 20 to the variable apples. It would have been incorrect to write the statement this way:

```
apples = "20"; // Wrong!
```

With quotation marks around it, 20 is no longer an integer. It is a string. Because apples was defined to be an integer variable, you can only store integers in it. The integer 20 and the string “20” are not the same thing. The fact that numbers can be represented as strings frequently confuses people who are new to programming. Just remember that strings are intended for humans to read. They are to be printed on computer screens or paper. Numbers, however, are intended primarily for mathematical operations. You cannot perform math on strings, and you cannot display numbers on the screen without first converting them to strings. Fortunately, cout handles this conversion automatically when you send a number to it.

# ## Checkpoint

+   2.6 Which of the following are legal C++ assignment statements?
+   a. a = 7;
+   b. 7 = a;
+   c. 7 = 7;

2.7 List all the variables and literals that appear below.

```
int main()
{
   int little;
   int big;
   little = 2;
   big = 2000;
   cout << "The little number is " << little << endl;
   cout << "The big number is " << big << endl;
   return 0;
}
```

2.8 When the above main function runs, what will display on the screen?