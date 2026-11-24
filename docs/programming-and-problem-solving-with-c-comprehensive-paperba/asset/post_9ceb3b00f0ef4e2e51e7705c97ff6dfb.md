
## Problem-Solving Case Study

```
onCorrectSide = (first <= last);
while (onCorrectSide) // Move last toward first
    switch (data[last].compareTo(splitVal))
    {
    case SAME : onCorrectSide = false;
                break;
    case BEFORE : last--;
                  onCorrectSide = (first <= last);
    }
    if (first < last)
    {
        Swap(data[first], data[last]);
        first++;
        last--;
    }
    while (first <= last);
splitPoint = last;
Swap(data[saveFirst], data[splitPoint]);
}
```

TESTING: These three functions are placed in a single file and included in a driver to be tested. Class Name defines ComparedTo, so let's read in names, sort them, and print them. Here is the driver and output from the run:

```
///////////////////////////////////////////////////////////
// Driver for the Quicksort algorithm.
///////////////////////////////////////////////////////////
#include <iostream>
#include "string.h"
#include "Quicksort.h"
using namespace std;
// Prompts for and reads a name from the standard input device
int main()
{
   Name data[15];
   // Read in 15 names
   for (int index = 0; index < 15; index++)
   {
      name = ReadName();
      data[index] = name;
// Sort 15 names.
QuickSort(data, 0, 14);
// Print first and last name in sorted order
for (int index = 0; index < 15; index++)
    cout << data[index].getFirstName() << " "
         << data[index].getLastName() << endl;
return 0;
}
```

```
Name ReadName()
{
    string first, middle, last;
    cout << "Enter first name: "; // Prompt for first name
    cin >> first; // Get first name
    cout << "Enter middle name: "; // Prompt for middle name
    cin >> middle; // Get middle name
    cout << "Enter last name: "; // Prompt for last name
    cin >> last; // Get last name
    Name name(first, middle, last); // Get last name
    return name;
}
```

Sample run:

![](img/072322c3be4443731901ac3fb2a79d1a_1017_0.png)

Enter last name: Red
Enter first name: Yellow
Enter middle name: Y
Enter last name: Yan
Enter middle name: Calvin
Enter middle name: Charles
Enter last name: Carson
Enter first name: Alfred
Enter middle name: Albert
Enter last name: Alred
Enter first name: Nell
Enter middle name: Nancy
Enter first name: Night
Enter last name: Carol
Enter middle name: Carter
Enter last name: Carton
Enter first name: Zoe
Enter middle name: Z
Enter last name: Z
Enter last name: Zebra
Enter first name: June
Enter middle name: May
Enter first name: July
Enter last name: Son
Enter middle name: Shine
Enter last name: Sunlight
Alfred Alred
Bill Black
Calvin Carson
Carol Carton
Gray Green
Jane Jones
June Jones
June July
Nell Night
Pansy Potter
Rose Red
Sam Smith
Son Sunlight
Yellow Yarn
Zoe Zebra

## Testing and Debugging

Recursion is a powerful technique when it is used correctly. When improperly used, however, recursion can lead to difficult-to-diagnose errors. The best way to debug a recursive algorithm is to construct it correctly in the first place. To be realistic, we give a few hints about where to look if an error occurs.

### Testing and Debugging Hints

- 1. Be sure there is a base case. If there is no base case, the algorithm continues to issue recursive calls until all memory has been used. Each time the function is called, either recursively or nonrecursively, stack space is allocated for the parameters and automatic local variables. If there is no base case to end the recursive calls, the run-time stack eventually overflows. An error message such as “Stack overflow” indicates that the base case is missing.
- 2. Make sure you have not used a While structure. The basic structure in a recursive algorithm is the If statement. There must be at least two cases: the recursive case and the base case. If the base case does nothing, the else-clause is omitted. The selection structure, however, must be present. If a While statement is used in a recursive algorithm, the While statement usually should not contain a recursive call.
- 3. As with nonrecursive functions, do not reference global variables directly within a recursive function unless you have justification for doing so.
- 4. Parameters that relate to the size of the problem must be value parameters, not reference parameters. The arguments that relate to the size of the problem are usually expressions. Arbitrary expressions can be passed only to value parameters.
- 5. Use your system’s debugger program (or use debug output statements) to trace a series of recursive calls. Inspecting the values of parameters and local variables often helps to pinpoint the locations of errors in a recursive algorithm.

## Summary

A recursive algorithm is expressed in terms of a smaller instance of itself. It must include a recursive case, for which the algorithm is expressed in terms of itself, and a base case, for which the algorithm is expressed in nonrecursive terms.

In many recursive problems, the smaller instance refers to a numeric argument that is being reduced with each call. In other problems, the smaller instance refers to the size of the data structure being manipulated. The base case is the one in which the size of the problem (in terms of either a value or a structure) reaches a point for which an explicit answer is known.

- ■ In the example of printing an array using recursion, the size of the problem was the size of the array. When the array size became 0, the entire array had been printed.
- ■ In the Towers of Hanoi game, the size of the problem was the number of disks to be moved. When only one was left on the beginning peg, it could be moved to its final destination.

Recursion incurs extra overhead that iteration doesn’t. Thus, in most cases, iteration is more efficient. For some problems, however, a recursive algorithm is the natural solution. In those situations, the corresponding iterative solution is likely to be more complex—programming the iterative version often involves manually implementing the equivalent of the call stack. While you may not use recursion on a regular basis, it is a powerful tool to have in your programming toolkit.

## Quick Check Answers

18.1.1 The base case. 18.1.2 A definition given in terms of a smaller version of itself. 18.1.3 An algorithm that expresses the solution of a problem in terms of a smaller version of itself. 18.1.4 We have infinite recursion, the equivalent of an infinite loop.
18.2.1 We base our answer on the fact that when N is 0, the answer is 1. The general case would be that when N is greater than 1, we recursively call it with a value of N that is one less than the value from 1 to N - 1, as we would for a loop. 18.2.2
1. Understand the problem. 2. Determine the base case(s). 3. Determine the recursive case(s). 18.3.1 When the number of circles equals 0. 18.3.2 recursive calls. The first is to move n - 1 circles from the beginning peg to the auxiliary peg and the second is to move n - 1 circles from the auxiliary peg to the ending peg. 18.4.1 The base case would be that if there are no elements remaining, we return. The recursive case would be that if there are elements remaining, we print the first element and then call the function recursively. 18.4.2 A recursive call is a call to the same function that is executed after the return from the recursive call. 18.4.3 That it could be solved more easily using iteration.
18.5.1 The base case would be that the link of the current node is NULL, so we print it. The general case would be that if the link of the current node is not NULL, we print the remainder of the list before printing the current node. 18.6.1 The nature of the problem in terms of its efficiency.

## Exam Preparation Exercises

- 1. Recursion is an alternative to
  - a. branching.
  - b. looping.
  - c. function invocation.
  - d. event handling.
- 2. A recursive function can be void or value returning. True or false?
- 3. When a function calls itself recursively, its parameters and local variables are saved on the run-time stack until it returns. True or false?
- 4. Tail recursion occurs when all of the processing happens at the end of the function, after the return from the recursive call. True or false?
- 5. Given the recursive formula F(N) = F(N - 2), with the base case F(0) = 0, what are the values of F(4), F(5), and F(6)? If any of the values are undefined, say so.
- 6. Given the recursive formula F(N) = F(N - 1) * 2, with the base case F(0) = 1, what are the values of F(3), F(4), and F(5)? If any of the values are undefined, say so.
- 7. What happens when a recursive function never encounters a base case?
- 8. Which practical limitation prevents a function from calling itself recursively forever?
- 9. A tail-recursive function would be more efficiently implemented with a loop in most cases. True or false?
- 10. When you develop a recursive algorithm to operate on a simple variable, what does the general case typically make smaller with each recursive call?
  - a. The data type of the variable
  - b. The number of times the variable is referenced
  - c. The value in the variable
