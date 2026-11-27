Because the size declarator is omitted, C++ counts the number of items in the initialization list and gives the array that many elements.

> **NOTE:** You *must* provide an initialization list if you leave out an array's size declarator. Otherwise, C++ doesn't know how large to make the array.

# ## 7.5 Processing Array Contents

**CONCEPT:** Individual array elements are processed like any other type of variable.

Processing array elements is no different than processing other variables. For example, the following statement multiplies hours[3] by the variable rate:

```
`pay = hours[3] * rate;`
```

And the following are examples of pre-increment and post-increment operations on array elements:

```
```cpp
int score[5] = {7, 8, 9, 10, 11};
++score[2]; // Pre-increment operation on the value in score[2]
score[4]++; // Post-increment operation on the value in score[4]
```
```

> **NOTE:** When using increment and decrement operators, be careful not to confuse the subscript with the array element. For example, the following statement decrements the variable count, but does nothing to the value in amount[count]:
> 
> `amount[count--];`
> 
> To decrement the value stored in amount[count], use the following statement:
> 
> `amount[count]--;`

Program 7-10 demonstrates the use of array elements in a simple mathematical statement. A loop steps through each element of the array, using the elements to calculate the gross pay of five employees.

```
```cpp
// This program stores, in an array, the hours worked by
// employees who all make the same hourly wage.
#include <iostream>
#include <iomanip>
using namespace std;
```
```