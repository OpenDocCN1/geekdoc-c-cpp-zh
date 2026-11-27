# 5. Rainfall Statistics Modification

Modify the Rainfall Statistics program you wrote for Programming Challenge 2 of Chapter 7. The program should display a list of months, sorted in order of rainfall, from highest to lowest.

# 6. String Selection Sort

Modify the selectionSort function presented in this chapter so it sorts an array of strings instead of an array of ints. Test the function with a driver program. Use Program 8-8 as a skeleton to complete.

```
Program 8-8
#include <iostream>
#include <string>
using namespace std;

int main()
{
   const int NUM_NAMES = 20;
   string names[NUM_NAMES] = {"Collins, Bill", "Smith, Bart", "Allen, Jim",
      "Griffin, Jim", "Stamey, Marty", "Rose, Geri",
      "Taylor, Terri", "Johnson, Jill",
      "Allison, Jeff", "Looney, Joe", "Wolfe, Bill",
      "James, Jean", "Weaver, Jim", "Pore, Bob",
      "Rutherford, Greg", "Javens, Renee",
      "Harrison, Rose", "Setzer, Cathy",
      "Pike, Gordon", "Holland, Beth" };

   // Insert your code to complete this program

   return 0;
}
```

# 7. Binary String Search

Modify the binarySearch function presented in this chapter so it searches an array of strings instead of an array of ints. Test the function with a driver program. Use Program 8-8 as a skeleton to complete. (The array must be sorted before the binary search will work.)

# 8. Search Benchmarks

Write a program that has an array of at least 20 integers. It should call a function that uses the linear search algorithm to locate one of the values. The function should keep a count of the number of comparisons it makes until it finds the value. The program then should call a function that uses the binary search algorithm to locate the same value. It should also keep count of the number of comparisons it makes. Display these values on the screen.

# 9. Sorting Benchmarks

Write a program that uses two identical arrays of at least 20 integers. It should call a function that uses the bubble sort algorithm to sort one of the arrays in ascending order. The function should keep a count of the number of exchanges it makes. The