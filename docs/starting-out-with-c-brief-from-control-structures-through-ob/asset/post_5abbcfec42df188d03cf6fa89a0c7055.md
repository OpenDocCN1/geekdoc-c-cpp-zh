
So, the expression
`*stPtr->testScores`
is the same as
`*(*stPtr).testScores`
The awkwardness of this last expression shows the necessity of the -> operator. Table 11-3 lists some expressions using the *, ->, and . operators, and describes what each references.

| Expression | Description |
| :--- | :--- |
| s->m | s is a structure pointer and m is a member. This expression accesses the m member of the structure pointed to by s. |
| *a.p | a is a structure variable and p, a pointer, is a member. This expression dereferences the value pointed to by p. |
| (*s).m | s is a structure pointer and m is a member. The * operator dereferences s, causing the expression to access the m member of the structure pointed to by s. This expression is the same as s->m. |
| *s->p | s is a structure pointer and p, a pointer, is a member of the structure pointed to by s. This expression accesses the value pointed to by p. (The -> operator dereferences s and the * operator dereferences p.) |
| *(*s).p | s is a structure pointer and p, a pointer, is a member of the structure pointed to by s. This expression accesses the value pointed to by p. (*s) dereferences s and the outermost * operator dereferences p. The expression *s->p is equivalent. |

## Checkpoint

Assume the following structure declaration exists for questions 11.11–11.15:

```
struct Rectangle
{
   int length;
   int width;
};
```

- 11.11 Write a function that accepts a Rectangle structure as its argument and displays the structure's contents on the screen.
- 11.12 Write a function that uses a Rectangle structure reference variable as its parameter and stores the user's input in the structure's members.
- 11.13 Write a function that returns a Rectangle structure. The function should store the user's input in the members of the structure before returning it.
- 11.14 Write the definition of a pointer to a Rectangle structure.
- 11.15 Assume rptr is a pointer to a Rectangle structure. Which of the expressions, A, B, or C, is equivalent to the following expression:
- rptr->width
- A) *rptr.width
- B) (*rptr).width
- C) rptr.(*width)

## 11.11 Unions

CONCEPT: A union is like a structure, except all the members occupy the same memory area.

A union, in almost all regards, is just like a structure. The difference is that all the members of a union use the same memory area, so only one member can be used at a time. A union might be used in an application where the program needs to work with two or more values (of different data types), but only needs to use one of the values at a time. Unions conserve memory by storing all their members in the same memory location.

Unions are declared just like structures, except the key word union is used instead of struct. Here is an example:

```
union PaySource
{
   short hours;
   float sales;
};
```

A union variable of the data type shown above can then be defined as

```
PaySource employee1;
```

The PaySource union variable defined here has two members: hours (a short), and sales (a float). The entire variable will only take up as much memory as the largest member (in this case, a float). The way this variable is stored on a typical PC is illustrated in Figure 11-5.

### Figure 11-5

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_646_0.png)

As shown in Figure 11-5, the union uses four bytes on a typical PC. It can store a short or a float, depending on which member is used. When a value is stored in the sales member, all four bytes are needed to hold the data. When a value is stored in the hours member, however, only the first two bytes are used. Obviously, both members can't hold values at the same time. This union is demonstrated in Program 11-10.

### Program 11-10

```
1 // This program demonstrates a union.
2 #include <iostream>
3 #include <iomanip>
4 using namespace std;
5
6 union PaySource
7 {
8 int hours; // Hours worked
9 float sales; // Amount of sales
10 };
11
12 int main()
13 {
14 PaySource employee1; // Define a union variable
15 char payType; // To hold the pay type
16 float payRate; // Hourly pay rate
17 float grossPay; // Gross pay
18
19 cout << fixed << showpoint << setprecision(2);
20 cout << "This program calculates either hourly wages or\n";
21 cout << "sales commission.\n";
22
23 // Get the pay type, hourly or commission.
24 cout << "Enter H for hourly wages or C for commission: ";
25 cin >> payType;
26
27 // Determine the gross pay, depending on the pay type.
28 if (payType == 'H' || payType == 'h')
29 {
30 // This is an hourly paid employee. Get the
31 // pay rate and hours worked.
32 cout << "What is the hourly pay rate? ";
33 cin >> payRate;
34 cout << "How many hours were worked? ";
35 cin >> employee1.hours;
36
37 // Calculate and display the gross pay.
38 grossPay = employee1.hours * payRate;
39 cout << "Gross pay: $ " << grossPay << endl;
40 }
41 else if (payType == 'C' || payType == 'c')
42 {
43 // This is a commission-paid employee. Get the
44 // amount of sales.
45 cout << "What are the total sales for this employee? ";
46 cin >> employee1.sales;
47
48 // Calculate and display the gross pay.
49 grossPay = employee1.sales * 0.10;
50 cout << "Gross pay: $ " << grossPay << endl;
51 }
else
{
   // The user made an invalid selection.
   cout << payType << " is not a valid selection.\n";
}
return 0;
}
```

### Program Output with Example Input Shown in Bold

This program calculates either hourly wages or
sales commission.
Enter H for hourly wages or C for commission: C [Enter]
What are the total sales for this employee? 5000 [Enter]
Gross pay: $500.00

### Program Output with Different Example Input Shown in Bold

This program calculates either hourly wages or
sales commission.
Enter H for hourly wages or C for commission: H [Enter]
What is the hourly pay rate? 20 [Enter]
How many hours were worked? 40 [Enter]
Gross pay: $800.00

Everything else you already know about structures applies to unions. For example, arrays of unions may be defined. A union may be passed as an argument to a function or returned from a function. Pointers to unions may be defined and the members of the union referenced by the pointer may be accessed with the -> operator.

### Anonymous Unions

The members of an anonymous union have names, but the union itself has no name. Here is the general format of an anonymous union declaration:

```
union
{
   member declaration;
   ...
};
```

An anonymous union declaration actually creates the member variables in memory, so there is no need to separately define a union variable. Anonymous unions are simple to use because the members may be accessed without the dot operator. Program 11-11, which is a modification of Program 11-10, demonstrates the use of an anonymous union.

### Program 11-11

```
// This program demonstrates an anonymous union.
#include <iostream>
#include <iomanip>
using namespace std;
int main()
{
union // Anonymous union
{
int hours;
float sales;
};

char payType; // To hold the pay type
float payRate; // Hourly pay rate
float grossPay; // Gross pay

cout << fixed << showpoint << setprecision(2);
cout << "This program calculates either hourly wages or\n";
cout << "sales commission.\n";

// Get the pay type, hourly or commission.
cout << "Enter H for hourly wages or C for commission: ";
cin >> payType;

// Determine the gross pay, depending on the pay type.
if (payType == 'H' || payType == 'h')
{
// This is an hourly paid employee. Get the
// pay rate and hours worked.
cout << "What is the hourly pay rate? ";
cin >> payRate;
cout << "How many hours were worked? ";
cin >> hours; // Anonymous union member

// Calculate and display the gross pay.
grossPay = hours * payRate;
cout << "Gross pay: $" << grossPay << endl;
}
else if (payType == 'C' || payType == 'c')
{
// This is a commission-paid employee. Get the
// amount of sales.
cout << "What are the total sales for this employee? ";
cin >> sales; // Anonymous union member

// Calculate and display the gross pay.
grossPay = sales * 0.10;
cout << "Gross pay: $" << grossPay << endl;
}
else
{
// The user made an invalid selection.
cout << payType << " is not a valid selection.\n";
}
return 0;
}
```
