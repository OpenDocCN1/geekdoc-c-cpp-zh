When the float variable f is assigned to the int variable i, the value being assigned (7.5) is truncated. After this code executes i will hold the value 7 and f will hold the value 7.5.

**NOTE:** When a floating-point value is truncated, it is not rounded. Assigning the value 7.9 to an int variable will result in the value 7 being stored in the variable.

**WARNING!** Floating-point variables can hold a much larger range of values than integer variables can. If floating-point value is being stored in an integer variable, and the whole part of the value (the part before the decimal point) is too large for the integer variable, an invalid value will be stored in the integer variable.

# ## 2.9 The bool Data Type

**CONCEPT:** Boolean variables are set to either true or false.

Expressions that have a true or false value are called _Boolean expressions_, named in honor of English mathematician George Boole (1815–1864).

The bool data type allows you to create small integer variables that are suitable for holding true or false values. Program 2-16 demonstrates the definition and assignment of a bool variable.

# ### Program 2-16

```
1 // This program demonstrates boolean variables.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7 bool boolValue;
8
9 boolValue = true;
10 cout << boolValue << endl;
11 boolValue = false;
12 cout << boolValue << endl;
13
14 return 0;
}
```

# ### Program Output

```
1
0
```

As you can see from the program output, the value true is represented in memory by the number 1, and false is represented by 0. You will not be using bool variables until Chapter 4, however, so just remember they are useful for evaluating conditions that are either true or false.