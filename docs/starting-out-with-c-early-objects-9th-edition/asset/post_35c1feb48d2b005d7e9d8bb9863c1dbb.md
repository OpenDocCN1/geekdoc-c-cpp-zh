
If the variable name is omitted from the prototype, the ampersand simply follows the data type. All of the following prototypes for the doubleNum function are correct.

```
void doubleNum(int &refVar);
void doubleNum(int& refVar);
void doubleNum(int &);
void doubleNum(int&);
```

Your instructor will let you know which form to use.

![](img/b0fd593dc94af7459b788a558d2ae110_403_0.png)

NOTE: The ampersand must appear in both the prototype and the header of any function that uses a reference variable as a parameter. It does not appear in the function call.

Program 6-23 demonstrates the use of a parameter that is a reference variable.

### Program 6-23

```
1 // This program uses a reference variable as a function parameter.
2 #include <iostream>
3 using namespace std;
4
5 // Function prototype. The parameter is a reference variable.
6 void doubleNum(int &refVar);
7
8 int main()
9 {
10 int value = 4;
11
12 cout << "In main, value is " << value << endl;
13 cout << "Now calling doubleNum..." << endl;
14 doubleNum(value);
15 cout << "Now back in main, value is " << value << endl;
16 return 0;
17 }
18
19 /*************************************************************
20 * doubleNum *
21 * This function's parameter is a reference variable. The & *
22 * tells us that. This means it receives a reference to the *
23 * original variable passed to it, rather than a copy of that *
24 * variable's data. The statement refVar *= 2 is doubling the *
25 * data stored in the value variable defined in main. *
26 **************************************************************/
27 void doubleNum (int &refVar)
28 {
29 refVar *= 2;
30 }
```

### Program Output

In main, value is 4
Now calling doubleNum...
Now back in main, value is 8

The parameter refVar in Program 6-23 “points” to the value variable in function main. When a program works with a reference variable, it is actually working with the variable it references, or points to. This is illustrated in Figure 6-14.

### Figure 6-14

![](img/b0fd593dc94af7459b788a558d2ae110_404_0.png)

Using reference variables as function parameters is especially useful when the purpose of the function is to accept input values to be stored in variables of the calling function. Another use of reference parameters is when multiple values must be sent back from the function. If the function is computing and sending back a single value, it is generally considered more appropriate to use a value-returning function and send the value back with a return statement.

Program 6-24 is a modification of Program 6-23. It adds a function getNum, which accepts an input from the user and stores it in userNum. However, the parameter userNum is a reference to main’s variable value, so that is where the input data is actually stored. Program 6-24 also rewrites the function doubleNum as a value-returning function. Notice in line 19 how main must now store the value when doubleNum returns it.

### Program 6-24

```
1 // This program uses 2 functions: a void function with a reference
2 // variable as a parameter, and a value-returning function.
3 #include <iostream>
4 using namespace std;
5
6 // Function prototypes
7 void getNum(int &);
8 int doubleNum(int);
9
10 int main()
11 {
12 int value;
13
14 // Call getNum to get a number and store it in value
15 getNum(value);
16
17 // Call doubleNum, passing it the number stored in value
18 // Assign value the number returned by the function
19 value = doubleNum(value);
20
21 // Display the resulting number
22 cout << "That value doubled is " << value << endl;
23 return 0;
24 }
```

### Program 6-24 (continued)

```
26 /******************************************************** getNum *
27 *
28 * This function stores user input data in main's value
29 * variable by using a reference variable as a parameter. *
30 *********************************************************/
31 void getNum(int &userNum)
32 {
33 cout << "Enter a number: ";
34 cin >> userNum;
35 }
36
37 /******************************************************** doubleNum *
38 *
39 * This function doubles the number it receives as an
40 * argument and returns it to main thru a return statement.*
41 *********************************************************/
42 int doubleNum (int number)
43 {
44 return number * 2;
45 }
```

### Program Output with Example Input Shown in Bold

Enter a number: 12[Enter]
That value doubled is 24

NOTE: Only variables may be passed by reference. If you attempt to pass a nonvariable argument, such as a literal, a constant, or an expression, into a reference parameter, an error will result.

If a function has more than one parameter that is a reference variable, you must use an ampersand for each of them in both the prototype and the function header. Here is the prototype for a function that uses four reference variable parameters:

```
void addThree(int &num1, int &num2, int &num3, int &sum);
```

and here is the function definition:

```
void addThree(int &num1, int &num2, int &num3, int &sum)
{
   cout << "Enter three integer values: ";
   cin >> num1 >> num2 >> num3;
   sum = num1 + num2 + num3;
}
```

Notice, however, that the addThree function really needed only one reference parameter, sum. The other three parameters could have received their arguments by value because the function was not changing them.

WARNING! Only use reference variables where they are absolutely needed. Any time you allow a function to alter a variable that's outside the function, you are creating potential debugging problems.

## When to Pass Arguments by Reference and When to Pass Arguments by Value

New programmers often have a problem determining when an argument should be passed to a function by reference and when it should be passed by value. The problem is further compounded by the fact that if a value must be “sent back” to the calling function there are two ways to do it: by using a reference parameter or by using a return statement. Here are some general guidelines.

- When an argument is a constant, it must be passed by value. Only variables can be passed by reference.
- When a variable passed as an argument should not have its value changed, it should be passed by value. This protects it from being altered.
- When exactly one value needs to be “sent back” from a function to the calling routine, it should generally be returned with a return statement rather than through a reference parameter.
- When two or more variables passed as arguments to a function need to have their values changed by that function, they should be passed by reference.
- When a copy of an argument cannot reasonably or correctly be made, such as when the argument is a file stream object, it must be passed by reference.

Here are three common instances when reference parameters are used.

- When data values being input in a function need to be known by the calling function
- When a function must change existing values in the calling function
- When a file stream object is passed to a function

Program 6-25 illustrates the first two of these uses. The getNums function uses reference variables as parameters so that it can store the values it inputs into the main function’s small and big variables. The orderNums function uses reference variables as parameters so that when it swaps the two items passed to it, the values will actually be swapped in the main function.

### Program 6-25

```
1 // This program illustrates two appropriate uses
2 // of passing arguments by reference.
3 #include <iostream>
4 using namespace std;
5
6 // Function prototypes
7 void getNums (int&, int&); // Uses reference parameters to input
8 // values in the function, but to actually
9 // store them in variables defined in main
10
11 void orderNums(int&, int&); // Uses reference parameters to change the
12 // values of existing values stored in main
13
```

### Program 6-25 (continued)

```
int main()
{
   int small, big;

   // Call getNums to input the two numbers
   getNums(small, big);

   // Call orderNums to put the numbers in order
   orderNums(small, big);

   // Display the new values
   cout << "The two input numbers ordered smallest to biggest are "
        << small << " and " << big << endl;

   return 0;
}
/********************************************************************
 *                             getNums                              *
 * The arguments passed into input1 and input2 are passed           *
 * by reference so that the values entered into them will           *
 * actually be stored in the memory space of main's small           *
 * and big variables.                                               *
 ********************************************************************/
void getNums(int &input1, int &input2)
{
   cout << "Enter an integer: ";
   cin >> input1;
   cout << "Enter a second integer: ";
   cin >> input2;
}
/********************************************************************
 *                            orderNums                             *
 * The arguments passed into num1 and num2 are passed by            *
 * reference so that if they are out of order main's                *
 * variables small and big can be swapped. Just swapping            *
 * num1 and num2 in orderNums's local memory would not              *
 * accomplish the desired result.                                   *
 ********************************************************************/
void orderNums (int &num1, int &num2)
{
   int temp;

   if (num1 > num2) // If the numbers are out of order, swap them
   {
      temp = num1;
      num1 = num2;
      num2 = temp;
   }
}
```

### Program Output With Example Input Shown in Bold

Enter an integer: 10[Enter]
Enter a second integer: 5[Enter]
The two input numbers ordered smallest to biggest are 5 and 10
