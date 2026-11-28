# Implicit Array Sizing

You can define an array without specifying its size by providing an initialization list that includes a value for every element. C++ counts the number of items in the initialization list and gives the array that many elements. For example, the following definition creates an array with five elements:

```
double ratings[] = {1.0, 1.5, 2.0, 2.5, 3.0};
```

> NOTE: You *must* specify an initialization list if you leave out the size declarator. Otherwise, C++ doesn't know how large to make the array.

# 8.5 Processing Array Contents

CONCEPT: Individual array elements are processed like any other type of variable.

Processing array elements is no different than processing other variables. For example, the following statement multiplies hours[3] by the variable rate:

```
pay = hours[3] * rate;
```

And the following are examples of pre-increment and post-increment operations on array elements:

```
int score[5] = {7, 8, 9, 10, 11};
++score[2]; // Pre-increment operation on the value in score[2]
score[4]++; // Post-increment operation on the value in score[4]
```

> NOTE: When using increment and decrement operators, be careful not to confuse the subscript with the array element. The following example illustrates the difference.

```
amount[count]--; // This decrements the value stored in amount[count]
amount[count--]; // This decrements the variable count, but does nothing to the value stored in amount[count]
```

Program 8-9 demonstrates the use of array elements in a simple mathematical statement. A loop steps through each element of the array, using the elements to calculate the gross pay of five employees.

# Program 8-9

```
1 // This program uses an array to store the hours worked by
2 // a set of employees who all make the same hourly wage.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
```