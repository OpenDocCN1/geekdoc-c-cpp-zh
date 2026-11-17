
Now the unsorted region is only two elements long; keep to the same successful strategy. The minimum element is 12. Swap it with the first value, 17:

![](img/a735f9b626e35f219906b2e4385b73b7_291_0.png)

That leaves you with an unprocessed region [12], but of course a region of length 1 is always sorted. You are done. Here is the C++ code:

```
for (int unsorted = 0; unsorted < size - 1; unsorted++)
{
    // Find the position of the minimum
    int min_pos = unsorted;
    for (int i = unsorted + 1; i < size; i++)
        if (values[i] < values[min_pos]) { min_pos = i; }
    // Swap the minimum into the sorted area
    if (min_pos != unsorted)
    {
        double temp = values[min_pos];
        values[min_pos] = values[unsorted];
        values[unsorted] = temp;
    }
}
```

This algorithm is simple to understand, but it is not very efficient. Computer scientists have studied sorting algorithms extensively and discovered significantly better algorithms. The sort function of the C++ library provides one such algorithm—see Special Topic 6.1 on page 263.

## Special Topic 6.3 Binary Search

![](img/a735f9b626e35f219906b2e4385b73b7_291_1.png)

When an array is sorted, there is a much faster search algorithm than the linear search of Section 6.2.6.

Consider the following sorted array values:

![](img/a735f9b626e35f219906b2e4385b73b7_291_2.png)

We would like to see whether the value 15 is in the array. Let's narrow our search by finding whether the value is in the first or second half of the array. The last point in the first half of the data set, values[3], is 9, which is smaller than the value we are looking for. Hence, we should look in the second half of the array for a match, that is, in the sequence:

![](img/a735f9b626e35f219906b2e4385b73b7_291_3.png)

Now the last value of the first half of this sequence is 17, hence, the value must be located in the sequence:

![](img/a735f9b626e35f219906b2e4385b73b7_291_4.png)

The last value of the first half of this very short sequence is 12, which is smaller than the value that we are searching, so we must look in the second half:

![](img/a735f9b626e35f219906b2e4385b73b7_291_5.png)

We still don't have a match because 15 != 17, and we cannot divide the subsequence further. If we wanted to insert 15 into the sequence, we would need to insert it just before values[5].
This search process is called a binary search, because we cut the size of the search in half in each step. That cutting in half works only because we know that the sequence of values is sorted. Here is an implementation in C++:

```
bool found = false;
int low = 0;
int high = size - 1;
int pos = 0;
while (low <= high && !found)
{
    pos = (low + high) / 2; // Midpoint of the subsequence
    if (values[pos] == searched_value) { found = true; }
    else if (values[pos] < searched_value) { low = pos + 1; } // Look in second half
    else { high = pos - 1; } // Look in first half
}
if (found) { cout << "Found at position " << pos; }
else { cout << "Not found. Insert before position " << pos; }
```

## 6.3 Arrays and Functions

When passing an array to a function, also pass the size of the array.

In this section, we will explore how to write functions that process arrays. A function that processes the values in an array needs to know the number of valid elements in the array. For example, here is a sum function that computes the sum of all elements in an array:

```
double sum(double values[], int size)
{
    double total = 0;
    for (int i = 0; i < size; i++)
    {
        total = total + values[i];
    }
    return total;
}
```

Note the special syntax for array parameter variables. When writing an array parameter variable, you place an empty [] behind the parameter name. Do not specify the size of the array inside the brackets.

When you call the function, supply both the name of the array and the size. For example,

```
double NUMBER_OF_SCORES = 10;
double scores[NUMBER_OF_SCORES];
scores = { 32, 54, 67.5, 29, 34.5, 80, 115, 44.5, 100, 65 };
double total_score = sum(scores, NUMBER_OF_SCORES);
```

You can also pass a smaller size to the function:

```
double partial_score = sum(scores, 5);
```

This call computes the sum of the first five elements of the scores array. Remember, the function has no way of knowing how many elements the array has. It simply relies on the size that the caller provides.

Array parameters are always reference parameters.

Array parameters are *always reference parameters*. (You will see the reason in Chapter 7.) Functions can modify array arguments, and those modifications affect the array that was passed into the function. For example, the following `multiply` function updates all elements in the array:

```cpp
void multiply(double values[], int size, double factor)
{
    for (int i = 0; i < size; i++)
    {
        values[i] = values[i] * factor;
    }
}
```

A function's return type cannot be an array.

You do *not* use an `&` symbol to denote the reference parameter in this case.

Although arrays can be function arguments, they cannot be function return types. If a function computes multiple values, the caller of the function must provide an array parameter variable to hold the result.

```cpp
void squares(int n, int result[])
{
    for (int i = 0; i < n; i++)
    {
        result[i] = i * i;
    }
}
```

When a function modifies the size of an array, it needs to tell its caller.

When a function changes the size of an array, it should indicate to the caller how many elements the array has after the call. The easiest way to do this is to return the new size. Here is an example—a function that adds input values to an array:

```cpp
int read_inputs(double inputs[], int capacity)
{
    int current_size = 0;
    double input;
    while (cin >> input)
    {
        if (current_size < capacity)
        {
            inputs[current_size] = input;
            current_size++;
        }
    }
    return current_size;
}
```

A function that adds elements to an array needs to know its capacity.

Note that this function also needs to know the capacity of the array. Generally, a function that adds elements to an array needs to know its capacity. You would call this function like this:

```cpp
const int MAXIMUM_NUMBER_OF_VALUES = 1000;
double values[MAXIMUM_NUMBER_OF_VALUES];
int current_size = read_inputs(values, MAXIMUM_NUMBER_OF_VALUES);
// values is a partially filled array; the current_size variable specifies its size
```

Alternatively, you can pass the size as a reference parameter. This is more appropriate for functions that modify an existing array:

```cpp
void append_inputs(double inputs[], int capacity, int& current_size)
{
    double input;
    while (cin >> input)
    {
        if (current_size < capacity)
        {
            inputs[current_size] = input;
            current_size++;
        }
    }
}
```

This function is called as

```
append_inputs(values, MAXIMUM_NUMBER_OF_VALUES, current_size);
```

After the call, the current_size variable contains the new size.

The following example program reads values from standard input, doubles them, and prints the result. The program uses three functions:

- The read_inputs function fills an array with the input values. It returns the number of elements that were read.
- The multiply function modifies the contents of the array that it receives, demonstrating that arrays are passed by reference.
- The print function does not modify the contents of the array that it receives.

## ch06/functions.cpp

```
#include <iostream>
using namespace std;
/**
 * Reads a sequence of floating-point numbers.
 * @param inputs an array containing the numbers
 * @param capacity the capacity of that array
 * @return the number of inputs stored in the array
 */
int read_inputs(double inputs[], int capacity)
{
    int current_size = 0;
    cout << "Please enter values, Q to quit:" << endl;
    bool more = true;
    while (more)
    {
        double input;
        cin >> input;
        if (cin.fail())
        {
            more = false;
        }
        else if (current_size < capacity)
        {
            inputs[current_size] = input;
            current_size++;
        }
    }
    return current_size;
}
/**
 * Multiplies all elements of an array by a factor.
 * @param values a partially filled array
 * @param size the number of elements in values
```
