
## Dangling Pointers and Memory Leaks

A pointer is said to be dangling if it is pointing to a memory location that has been freed by a call to delete. When you access a dangling pointer, you are trying to use memory that has already been freed and returned to the heap. In fact, such memory may already be reallocated by another call to new. The use of dangling pointers can cause errors in your program that are difficult to trace. You can avoid the use of dangling pointers by setting pointers to 0 as soon as they are freed, as shown in the examples above.

A memory leak is said to occur in your program if after you have finished using a block of memory allocated for new, you forget to free it via delete. The leaked block of memory remains unavailable for use until the program terminates. Memory leaks are especially serious when they occur in loops. They are even more serious in programs such as Web servers and other network programs that are expected to run for months or even years without being shut down. Over time, a Web server with a memory leak will exhaust all memory in the computer on which it is running, requiring both it and the computer to be shut down and restarted.

> WARNING! Only use pointers with delete that were previously used with new. If you use a pointer with delete that does not reference dynamically allocated memory, unexpected problems could result!

Program 10-14 demonstrates the use of new and delete. It asks for sales figures for any number of days. The figures are stored in a dynamically allocated array and then totaled and averaged.

### Program 10-14

```
1 // This program totals and averages the sales figures for
2 // any number of days. The figures are stored in a
3 // dynamically allocated array.
4 #include <iostream>
5 #include <iomanip>
6 using namespace std;
7
8 int main()
9 {
10   double *sales, // To dynamically allocate an array
11         total = 0.0, // Accumulator
12         average; // To hold average sales
13
14   int numDays; // To hold number of days of sales
15
16   // Get number of days of sales
17   cout << "How many days of sales figures do you wish ";
18   cout << "to process? ";
19   cin >> numDays;
20
21   // Dynamically allocate an array large enough
22   // to hold that many days of sales amounts
23   sales = new double[numDays]; // Allocate memory
```

### Program 10-14 (continued)

```
// Get the sales figures for each day
cout << "Enter the sales figures below.\n";
for (int count = 0; count < numDays; count++)
{
    cout << "Day " << (count + 1) << ": ";
    cin >> sales[count];
}
// Calculate the total sales
for (int count = 0; count < numDays; count++)
{
    total += sales[count];
}
// Calculate the average sales per day
average = total / numDays;
// Display the results
cout << setprecision(2) << fixed << showpoint;
cout << "\n\nTotal Sales: $" << total << endl;
cout << "Average Sales: $" << average << endl;
// Free dynamically allocated memory
delete [] sales;
sales = 0;
return 0;
}
```

### Program Output with Example Input Shown in Bold

```
How many days of sales figures do you wish to process? 5[Enter]
Enter the sales figures below.
Day 1: 898.63[Enter]
Day 2: 652.32[Enter]
Day 3: 741.85[Enter]
Day 4: 852.96[Enter]
Day 5: 921.37[Enter]

Total Sales: $4067.13
Average Sales: $813.43
```

The statement in line 23 dynamically allocates memory for an array of doubles, using the value in numDays as the number of elements. The new operator returns the starting address of the memory allocated, and this address is assigned to the sales pointer variable. The sales variable is then used throughout the program to store the sales amounts in the array and perform the necessary calculations. In line 48 the delete operator is used to free the allocated memory.

Notice that in line 49 the value 0 is assigned to the sales pointer. It is good practice to store 0 in a pointer variable after using delete on it. First, it prevents code from inadvertently using the pointer to access the area of memory that was freed. Second, it prevents errors from occurring if delete is accidentally called on the pointer again. The delete operator is designed to have no effect when used on a null pointer.

## 10.10 Focus on Software Engineering: Returning Pointers from Functions

**CONCEPT:** Functions can return pointers, but you must be sure the item the pointer references still exists.

It is often useful for a function to dynamically allocate storage for an object, fill the object with data, and return its address. Consider a function that returns for a given positive integer n the sequence of the first n integer squares. For example, if the function is passed the value 4, it returns an array whose elements are 1, 4, 9, and 16.

When called, the function allocates an array of the given size, sets the elements of the array to the required values, and returns the address of the base of the array.

```
int *squares(int n)
{
   // Allocate an array of size n
   int *sqrarray = new int[n];

   // Fill the array with squares
   for (int k = 0; k < n; k++)
      sqrarray[k] = (k + 1) * (k + 1);

   // Return base address of allocated array
   return sqrarray;
}
```

Program 10-15 shows another example. This program contains a function that returns a pointer to an array of random numbers. The function accepts an integer size, dynamically allocates an array of the given size, and then populates the array with random values. The function uses the system clock to seed the random number generator. Notice that the array containing the random numbers is only deleted after the function main is done with it.

### Program 10-15

```
// This program demonstrates a function that returns
// a pointer.
#include <iostream>
#include <cstdlib> // For rand and srand
#include <ctime> // For the time function
using namespace std;

// Function prototype
int *getRandomNumbers(int);
```

### Program 10-15 (continued)

```
int main()
{
    int *numbers; // To point to the numbers
    // Get an array of five random numbers
    numbers = getRandomNumbers(5);
    // Display the numbers
    for (int count = 0; count < 5; count++)
        cout << numbers[count] << endl;
    // Free the memory
    delete [] numbers;
    numbers = 0;
    return 0;
}
/**********************************************************************
* The getRandomNumbers function returns a pointer *
* to an array of random integers. The parameter *
* indicates the number of numbers requested. *
**********************************************************************/
int *getRandomNumbers(int size)
{
    int *array; // Array to hold the numbers
    // Return null if size is zero or negative
    if (size <= 0)
        return NULL;
    // Dynamically allocate the array
    array = new int[size];
    // Seed the random number generator by passing
    // the return value of time(0) to srand
    srand(time(0));
    // Populate the array with random numbers
    for (int count = 0; count < size; count++)
        array[count] = rand();
    // Return a pointer to the array
    return array;
}
```

### Program Output with Example Input Shown in Bold

```
2712
9656
24493
12483
7633
```

A function can safely return a pointer to dynamically allocated storage that has not yet been deleted. In contrast, functions should not return pointers to local variables because the storage for such variables is automatically deallocated upon return. Consider the following function, which returns the address of a local array:

```
int *errSquares(int n)
{
    // Assume n is less than 100, use local array
    int array[100];

    // Fill the array with squares
    for (int k = 0; k < n; k++)
        array[k] = (k+1) * (k+1);

    // Return base address of local array
    return array;
}
```

A call such as

```
int *arr = errSquares(5);
```

will return the address of an array that has already been deallocated. Trying to access an element of such an array, as in

```
cout << arr[0];
```

will result in a reference to non-existent storage and cause an error.

> NOTE: Storage for a static local variable is not deallocated upon return, so a function returning a pointer to such a variable will not trigger the kind of error we are talking about here. Such a function, however, may cause other types of errors whose discussion is beyond the scope of this book.

## Checkpoint

10.9 Assuming array is an array of ints, which of the following program segments will display “True” and which will display “False”?

- A) if (array < &array[1])
    cout << "True";
else
    cout << "False";

- B) if (array[4] < &array[1])
    cout << "True";
else
    cout << "False";

- C) if (array == array[2])
    cout << "True";
else
    cout << "False";

- D) if (array == &array[0])
    cout << "True";
else
    cout << "False";
