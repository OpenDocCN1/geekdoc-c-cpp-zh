Even though the size declarator of an array definition must be a constant or a literal, subscript numbers can be stored in variables. This makes it possible to use a loop to “cycle through” an entire array, performing the same operation on each element. For example, look at the following code:

```
const int ARRAY_SIZE = 5;
int numbers[ ARRAY_SIZE ];
for (int count = 0; count < ARRAY_SIZE; count++)
    numbers[ count ] = 99;
```

This code first defines a constant int named ARRAY_SIZE and initializes it with the value 5. Then it defines an int array named numbers, using ARRAY_SIZE as size declarator. As a result, the numbers array will have five elements. The for loop uses a counter variable named count. This loop will iterate five times, and during the loop iterations the count variable will take on the values 0 through 4.

VideoNote
Accessing Array Elements with a Loop

Notice that the statement inside the loop uses the count variable as a subscript. It assigns 99 to numbers[ count ]. During the first iteration, 99 is assigned to numbers[ 0 ]. During the next iteration, 99 is assigned to numbers[ 1 ]. This continues until 99 has been assigned to all of the array’s elements. Figure 7-8 illustrates that the loop’s initialization, test, and update expressions have been written so the loop starts and ends the counter variable with valid subscript values (0 through 4). This ensures that only valid subscripts are used in the body of the loop.

# Figure 7-8

![](bbox=[0.225, 0.525, 0.795, 0.695])

Program 7-1 could be simplified by using two for loops: one for inputting the values into the array and another for displaying the contents of the array. This is shown in Program 7-2.

# Program 7-2

```
// This program asks for the number of hours worked
// by six employees. It stores the values in an array.
#include <iostream>
using namespace std;
```