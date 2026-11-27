
Here is the definition of a function that uses a pointer parameter:

```cpp
void doubleValue(int *val)
{
    *val *= 2;
}
```

The purpose of this function is to double the variable pointed to by val with the following statement:

```cpp
*val *= 2;
```

When val is dereferenced, the *= operator works on the variable pointed to by val. This statement multiplies the original variable, whose address is stored in val, by two. Of course, when the function is called, the address of the variable that is to be doubled must be used as the argument, not the variable itself. Here is an example of a call to the doubleValue function:

```cpp
doubleValue(&number);
```

This statement uses the address operator (&) to pass the address of number into the val parameter. After the function executes, the contents of number will have been multiplied by two. The use of this function is illustrated in Program 9-11.

Program 9-11

```cpp
1 // This program uses two functions that accept addresses of
2 // variables as arguments.
3 #include <iostream>
4 using namespace std;
5
6 // Function prototypes
7 void getNumber(int *);
8 void doubleValue(int *);
9
10 int main()
11 {
12     int number;
13
14     // Call getNumber and pass the address of number.
15     getNumber(&number);
16
17     // Call doubleValue and pass the address of number.
18     doubleValue(&number);
19
20     // Display the value in number.
21     cout << "That value doubled is " << number << endl;
22
23     return 0;
24 }
25 /***************************************************************************
26  * Definition of getNumber. The parameter, input, is a pointer.           *
27  * This function asks the user for a number. The value entered            *
28  * is stored in the variable pointed to by input.                         *
29  ***************************************************************************/
30
31 void getNumber(int *input)
32 {
33    cout << "Enter an integer number: ";
34    cin >> *input;
35 }
36
37 /***************************************************************************
38  * Definition of doubleValue. The parameter, val, is a pointer.           *
39  * This function multiplies the variable pointed to by val by             *
40  * two.                                                                   *
41  ***************************************************************************/
42
43 void doubleValue(int *val)
44 {
45    *val *= 2;
46 }
```

**Program Output with Example Input Shown in Bold**
Enter an integer number: 10 [Enter]
That value doubled is 20

Program 9-11 has two functions that use pointers as parameters. Notice the function prototypes:

```cpp
void getNumber(int *);
void doubleValue(int *);
```

Each one uses the notation int * to indicate the parameter is a pointer to an int. As with all other types of parameters, it isn't necessary to specify the name of the variable in the prototype. The * is required, though.

The getNumber function asks the user to enter an integer value. The following cin statement, in line 34, stores the value entered by the user in memory:

```cpp
cin >> *input;
```

The indirection operator causes the value entered by the user to be stored, not in input, but in the variable pointed to by input.

> **WARNING** It's critical that the indirection operator be used in the statement above. Without it, cin would store the value entered by the user in input, as if the value were an address. If this happens, input will no longer point to the number variable in function main. Subsequent use of the pointer will result in erroneous, if not disastrous, results.

When the getNumber function is called in line 15, the address of the number variable in function main is passed as the argument. After the function executes, the value entered by the user is stored in number. Next, the doubleValue function is called in line 18, with the address of number passed as the argument. This causes number to be multiplied by two.

Pointer variables can also be used to accept array addresses as arguments. Either subscript or pointer notation may then be used to work with the contents of the array. This is demonstrated in Program 9-12.

## Program 9-12

```cpp
// This program demonstrates that a pointer may be used as a
// parameter to accept the address of an array.
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
void getSales(double *, int);
double totalSales(double *, int);

int main()
{
   const int QTRS = 4;
   double sales[QTRS];

   // Get the sales data for all quarters.
   getSales(sales, QTRS);

   // Set the numeric output formatting.
   cout << fixed << showpoint << setprecision(2);

   // Display the total sales for the year.
   cout << "The total sales for the year are $";
   cout << totalSales(sales, QTRS) << endl;
   return 0;
}

//************************************************************
// Definition of getSales. This function uses a pointer to accept
// the address of an array of doubles. The function asks the user
// to enter sales figures and stores them in the array.
//************************************************************
void getSales(double *arr, int size)
{
   for (int count = 0; count < size; count++)
   {
      cout << "Enter the sales figure for quarter ";
      cout << (count + 1) << ": ";
      cin >> arr[count];
   }
}

/****************************************************************
 * Definition of totalSales. This function uses a pointer to    *
 * accept the address of an array. The function returns the total *
 * of the elements in the array.                                *
 ****************************************************************/
double totalSales(double *arr, int size)
{
   double sum = 0.0;

   for (int count = 0; count < size; count++)
   {
      sum += *arr;
      arr++;
   }
   return sum;
}
```

## Program Output with Example Input Shown in Bold

Enter the sales figure for quarter 1: 10263.98 [Enter]
Enter the sales figure for quarter 2: 12369.69 [Enter]
Enter the sales figure for quarter 3: 11542.13 [Enter]
Enter the sales figure for quarter 4: 14792.06 [Enter]
The total sales for the year are $48967.86

Notice that in the getSales function in Program 9-12, even though the parameter arr is defined as a pointer, subscript notation is used in the cin statement in line 39:

```cpp
cin >> arr[count];
```

In the totalSales function, arr is used with the indirection operator in line 54:

```cpp
sum += *arr;
```

And in line 55, the address in arr is incremented to point to the next element:

```cpp
arr++;
```

> NOTE: The two previous statements could be combined into the following statement:
> sum += *arr++;
> The * operator will first dereference arr, then the ++ operator will increment the address in arr.

## Pointers to Constants

You have seen how an item's address can be passed into a pointer parameter, and how the pointer can be used to modify the item that was passed as an argument. Sometimes it is necessary to pass the address of a const item into a pointer. When this is the case, the pointer must be defined as a pointer to a const item. For example, consider the following array definition:

```cpp
const int SIZE = 6;
const double payRates[SIZE] = { 18.55, 17.45,
                                12.85, 14.97,
                                10.35, 18.89 };
```

In this code, payRates is an array of const doubles. This means that each element in the array is a const double, and the compiler will not allow us to write code that changes the array's contents. If we want to pass the payRates array into a pointer parameter, the parameter must be declared as a pointer to const double. The following function shows such an example:

```cpp
void displayPayRates(const double *rates, int size)
{
    // Set numeric output formatting.
    cout << setprecision(2) << fixed << showpoint;

    // Display all the pay rates.
    for (int count = 0; count < size; count++)
        cout << "Pay rate for employee " << (count + 1)
             << " is $" << *(rates + count) << endl;
}
```

In the function header, notice that the rates parameter is defined as a pointer to const double. It should be noted that the word const is applied to the thing that rates points to, not rates itself. This is illustrated in Figure 9-8.

## Figure 9-8

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_539_0.png)

Because rates is a pointer to a const, the compiler will not allow us to write code that changes the thing that rates points to.

In passing the address of a constant into a pointer variable, the variable must be defined as a pointer to a constant. If the word const had been left out of the definition of the rates parameter, a compiler error would have resulted.

## Passing a Nonconstant Argument into a Pointer to a Constant

Although a constant's address can be passed only to a pointer to const, a pointer to const can also receive the address of a nonconstant item. For example, look at Program 9-13.
