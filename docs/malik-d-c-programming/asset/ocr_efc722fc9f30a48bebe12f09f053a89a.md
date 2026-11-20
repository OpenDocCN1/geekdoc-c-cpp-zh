The statement in Line 6 first reads and stores the string Sheila into the variable firstName and then skips the space after Sheila and reads and stores the string Mann into the variable lastName. Next, the statement in Line 7 skips the blank after Mann and reads and stores 23 into the variable age and then skips the blank after 23 and reads and stores 120.5 into the variable weight.

The statements in Lines 8, 9, and 10 produce the third, fourth, and fifth lines of the sample run.

> During programming execution, if more than one value is entered in a line, these values must be separated by at least one blank or tab. Alternately, one value per line can be entered.

# Variable Initialization

Remember, there are two ways to initialize a variable: by using the assignment statement and by using a read statement. Consider the following declaration:

```
int feet;
int inches;
```

Consider the following two sets of code:

```
(a) feet = 35;
 inches = 6;
 cout << "Total inches = "
 << 12 * feet + inches;

(b) cout << "Enter feet: ";
 cin >> feet;
 cout << endl;
 cout << "Enter inches: ";
 cin >> inches;
 cout << endl;
 cout << "Total inches = "
 << 12 * feet + inches;
```

In (a), feet and inches are initialized using assignment statements, and in (b), these variables are initialized using input statements. However, each time the code in (a) executes, feet and inches are initialized to the same value unless you edit the source code, change the value, recompile, and run. On the other hand, in (b), each time the program runs, you are prompted to enter values for feet and inches. Therefore, a read statement is much more versatile than an assignment statement.

Sometimes it is necessary to initialize a variable by using an assignment statement. This is especially true if the variable is used only for internal calculation and not for reading and storing data.

Recall that C++ does not automatically initialize variables when they are declared. Some variables can be initialized when they are declared, whereas others must be initialized using either an assignment statement or a read statement.