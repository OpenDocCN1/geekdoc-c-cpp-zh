
## Starting with Array Element 1

Some instructors prefer that you not use array element 0 and, instead, begin storing the actual data in element 1 when you are modeling something in the real world that logically begins with 1. The months of the year are a good example. In this case you would declare the name and days arrays to each have 13 elements and would initialize them like this:

```
string name[NUM_MONTHS+1] =
{ " ", "January", "February", "March", "April",
 "May", "June", "July", "August",
 "September", "October", "November", "December" };
```

```
int days[NUM_MONTHS+1] = {0, 31, 28, 31, 30,
 31, 30, 31, 31,
 30, 31, 30, 31};
```

Notice that array element 0 is not used. It just holds a dummy value. This allows the name of the first month, January, to be stored in name[1], the name of the second month, February, to be stored in name[2], and so on. Likewise, the number of days in January is found in days[1], the number of days in February in days[2], and so on.

Here is what the loop found in lines 22 through 26 of Program 8-6 would look like if the arrays were defined and initialized as we have done here. It displays the contents of array elements 1 through 12, instead of elements 0 through 11 as before.

```
for (int month = 1; month <= NUM_MONTHS; month++)
{
 cout << setw(9) << left << name[month] << " has ";
 cout << days[month] << " days.\n";
}
```

If the actual data is stored beginning with element 1, it is also not necessary to offset array subscripts by 1 to locate a particular piece of data. Here is what the loop in lines 26 and 27 of Program 8-7 that lists each month number with its name would look like:

```
for (int month = 1; month <= NUM_MONTHS; month++)
 cout << setw(2) << month << " " << name[month] << endl;
```

And lines 34 and 35 of Program 8-7 that display the number of days in a month selected by the user would look like this:

```
cout << "The month of " << name[choice] << " has "
 << days[choice] << " days.\n";
```

Versions of Programs 8-5, 8-6, and 8-7 that store data values beginning with element 1 can be found in the Chapter 8 folder of the book’s companion website in files pr8-05B.cpp, pr8-06B.cpp, and pr8-07B.cpp, respectively.

## Partial Array Initialization

When an array is being initialized, C++ does not require a value for every element. It’s possible to only initialize part of an array, like this:

```
int numbers[7] = {1, 2, 4, 8};
```

This definition only initializes the first four elements of a seven-element array, as illustrated in Figure 8-10.

### Figure 8-10

![](img/34e6087a6b084e502c9233c5b61bc3ee_545_0.png)

Notice in Figure 8-10 that the uninitialized elements have all been set to zero. This is what happens when a numeric array is partially initialized. When an array of string objects is partially initialized, the uninitialized elements will all contain empty strings, that is, strings of length 0. This is true even if the partially initialized array is defined locally. If a local array is *completely* uninitialized, however, its elements will contain “garbage,” just like other local variables. Program 8-8 shows the contents of the numbers array after it is partially initialized.

### Program 8-8

```
// This program has a partially initialized array.
#include <iostream>
using namespace std;

int main ()
{
   const int SIZE = 7;
   int numbers[SIZE] = {1, 2, 4, 8}; // Initialize the first 4 elements

   cout << "Here are the contents of the array:\n";
   for (int index = 0; index < SIZE; index++)
      cout << numbers[index] << " ";
   cout << endl;
   return 0;
}
```

### Program Output

```
Here are the contents of the array:
1 2 4 8 0 0 0
```

Although an array initialization list can have fewer values than the array has elements, it is not allowed to have *more* values than the array can hold. The following statement would be illegal because the `numbers` array can only hold 7 values, but the initialization list contains 8 values.

```
int numbers[7] = {1, 2, 4, 8, 3, 5, 7, 9}; // NOT legal!
```

Also, if you leave an element uninitialized, you must leave all the elements that follow it uninitialized as well. C++ does not provide a way to skip elements in the initialization list. Here is another example that is illegal.

```
int numbers[7] = {1, , 4, , 3, 5, 7}; // NOT legal!
```

## Implicit Array Sizing

You can define an array without specifying its size by providing an initialization list that includes a value for every element. C++ counts the number of items in the initialization list and gives the array that many elements. For example, the following definition creates an array with five elements:

```
double ratings[] = {1.0, 1.5, 2.0, 2.5, 3.0};
```

> NOTE: You *must* specify an initialization list if you leave out the size declarator. Otherwise, C++ doesn't know how large to make the array.

## 8.5 Processing Array Contents

CONCEPT: Individual array elements are processed like any other type of variable.

Processing array elements is no different than processing other variables. For example, the following statement multiplies hours[3] by the variable rate:

```
pay = hours[3] * rate;
```

And the following are examples of pre-increment and post-increment operations on array elements:

```
int score[5] = {7, 8, 9, 10, 11};
++score[2];       // Pre-increment operation on the value in score[2]
score[4]++;       // Post-increment operation on the value in score[4]
```

> NOTE: When using increment and decrement operators, be careful not to confuse the subscript with the array element. The following example illustrates the difference.

```
amount[count]--;  // This decrements the value stored in amount[count]
amount[count--];  // This decrements the variable count, but does
                  // nothing to the value stored in amount[count]
```

### Program 8-9

```
// This program uses an array to store the hours worked by
// a set of employees who all make the same hourly wage.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    const int NUM_WORKERS = 5; // Set the number of employees
    int hours[NUM_WORKERS]; // Array to hold each employee's hours
    double payRate; // Hourly pay rate for all employees

    // Input hours worked by each employee
    cout << "Enter the hours worked by \n";
    for (int worker = 0; worker < NUM_WORKERS; worker++)
    {
        cout << "Employee #" << (worker+1) << ": ";
        cin >> hours[worker];
    }

    // Input the hourly pay rate for all employees
    cout << "\nEnter the hourly pay rate for all the employees: ";
    cin >> payRate;

    // Display each employee's gross pay
    cout << "\nHere is the gross pay for each employee:\n";
    cout << fixed << showpoint << setprecision(2);
    for (int worker = 0; worker < NUM_WORKERS; worker++)
    {
        double grossPay = hours[worker] * payRate;
        cout << "Employee #" << (worker + 1);
        cout << ": $" << setw(7) << grossPay << endl;
    }
    return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter the hours worked by
Employee #1: 5[Enter]
Employee #2: 10[Enter]
Employee #3: 15[Enter]
Employee #4: 20[Enter]
Employee #5: 40[Enter]

Enter the hourly pay rate for all the employees: 12.75[Enter]

Here is the gross pay for each employee:
Employee #1: $ 63.75
Employee #2: $ 127.50
Employee #3: $ 191.25
Employee #4: $ 255.00
Employee #5: $ 510.00

Array elements can be used in all the same ways regular variables can. You have seen how to read in a value and store it in an array element, how to assign a value to an array element, and how to display an element's value.

Array elements can also be used in relational expressions. For example, the following if statement tests cost[20] to determine whether it is less than cost[0]:

```
if (cost[20] < cost[0])
```

And this line begins a while loop that iterates as long as value[place] does not equal 0:

```
while (value[place] != 0)
```

## Copying One Array to Another

We have already discussed that you cannot simply assign one array to another. To copy the contents of one array to another, you must assign each element of the first array, one at a time, to the corresponding element of the second array. The following code segment uses a for loop to do this.

```
const int SIZE = 6;
int arrayA[SIZE] = {10, 20, 30, 40, 50, 60};
int arrayB[SIZE] = { 2, 4, 6, 8, 10, 12};
for (int index = 0; index < SIZE; index++)
    arrayA[index] = arrayB[index];
```

On the first iteration of the loop, index = 0, so arrayA[0] is assigned the value stored in arrayB[0]. On the second iteration, index = 1, so arrayA[1] is assigned the value stored in arrayB[1]. This continues until, one by one, all the elements of arrayB are copied to arrayA. When the loop is finished executing, both arrays will contain the values 2, 4, 6, 8, 10, 12.

This code can be found in the program ArrayCopy.cpp in the Chapter 8 folder on the book’s companion website.

## Comparing Two Arrays

Just as you cannot copy one array to another with a single statement, you also cannot compare the contents of two arrays with a single statement. That is, you cannot use the == operator with the names of two arrays to determine whether the arrays are equal. The following code appears to compare the contents of two arrays, but in reality does not.

```
int arrayA[] = { 5, 10, 15, 20, 25 };
int arrayB[] = { 5, 10, 15, 20, 25 };

if (arrayA == arrayB) // This is a mistake
    cout << "The arrays are the same.\n";
else
    cout << "The arrays are not the same.\n";
```

When you use the == operator with array names, the operator compares the beginning memory addresses of the arrays, not the contents of the arrays. The two arrays in this code will obviously have different memory addresses. Therefore, the result of the expression arrayA == arrayB is false and the code reports that the arrays are not the same.

To compare the contents of two arrays, you must compare their individual elements. For example, look at the following code.

```
const int SIZE = 5;
int arrayA[SIZE] = { 5, 10, 15, 20, 25 };
int arrayB[SIZE] = { 5, 10, 15, 20, 25 };
bool arraysEqual = true; // Flag variable
int count = 0; // Loop counter variable
```
