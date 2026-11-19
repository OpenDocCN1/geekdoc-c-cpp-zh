
## PROGRAMMING EXERCISES

### Sections 16.2–16.4

- *16.1 (invalid_argument)Listing 6.18 gives the hex2Dec(const string& hexString) function that returns a decimal number from a hex string. Implement the hex2Dec function to throw an invalid_argument exception if the string is not a hex string. Write a test program that prompts the user to enter a hex number as a string and display the number in decimal.

- *16.2 (invalid_argument)Programming Exercise 6.40 specifies the bin2Octal(const string& binaryString) function that returns an octal number from a binary string. Implement the bin2Octal function to throw an invalid_argument exception if the string is not a binary string. Write a test program that prompts the user to enter a binary number as a string and displays the octal number.

- *16.3 (Modify the Course class) Rewrite the addStudent function in the Course class in Listing 11.16, Course.cpp to throw a runtime_error if the number of students exceeds the capacity.

- *16.4 (Modify the Rational class) Rewrite the subscript operator function in the Rational class in Listing 14.8, RationalWithOperators.cpp to throw a runtime_error if the index is not 0 or 1.

### Sections 16.5–16.10

- *16.5 (HexFormatException) Implement the hex2Dec function in Programming Exercise 16.1 to throw a HexFormatException if the string is not a hex string. Define a custom exception class named HexFormatException. Write a test program that prompts the user to enter a hex number as a string and displays the number in decimal.

![](img/ee1edca5e149dc7b6a059a942086b278_647_0.png)

- *16.6 (BinaryFormatException) Implement the bin2Octal function in Programming Exercise 16.2 to throw a BinaryFormatException if the string is not a binary string. Define a custom exception class named BinaryFormatException. Write a test program that reads a binary number as a string, invokes the bin2Octal function, and displays the octal number.

- *16.7 (Modify Rational class) Section 14.4, “Overloading the Subscript Operator [],” introduced how to overload the subscript operator [] in the Rational class. If the subscript is neither 0 nor 1, the function throws a runtime_error exception. Define a custom exception called IllegalSubscriptException and let the function operator throw an IllegalSubscriptException if the subscript is neither 0 nor 1. Write a test program with a try-catch block to handle this type of exception.

- *16.8 (Modify StackOfIntegers class) In Section 10.9, “Case Study: The StackOfIntegers Class,” you defined a stack class for integers. Define a custom exception class named EmptyStackException and let the pop and peek functions throw an EmptyStackException if the stack is empty. Write a test program with a try-catch block to handle this type of exception.

- *16.9 (Algebra: solve 3 x 3 linear equations) Programming Exercise 12.24 solves a 3 x 3 system of linear equation. Write the following function to solve the equation.

```
vector<double> solveLinearEquation(
 vector<double> b)
```

The parameter a stores {{a11, a12, a13}, {a21, a22, a23}, {a31, a32, a33}} and b stores {b1, b2, b3}. The solution for {x, y, z} is returned in a vector of three elements. The function throws a runtime_error if |A| is 0 and an invalid_argument if the size of a, a[0], a[1], a[2], and b is not 3.

Write a program that prompts the user to enter a11, a12, a13, a21, a22, a23, a31, a32, a33, b1, b2, and b3, and displays the result. If |A| is 0, report that “The equation has no solution”. The sample runs are the same as in Programming Exercise 12.24.

## CHAPTER 17

## RECURSION

### Objectives

- To describe what a recursive function is and the benefits of using recursion (§17.1).

- To develop recursive programs for recursive mathematical functions (§17.2–17.3).

- To explain how recursive function calls are handled in a call stack (§17.12–17.3).

- To think recursively (§17.4).

- To use an overloaded helper function to derive a recursive function (§17.5).

- To solve selection sort using recursion (§17.5.1).

- To solve binary search using recursion (§17.5.2).

- To solve the Towers of Hanoi problem using recursion (§17.6).

- To solve the Eight Queens problem using recursion (§17.7).

- To understand the relationship and difference between recursion and iteration (§17.8).

- To know tail-recursive functions and why they are desirable (§17.9).

### 17.1 Introduction

> Key Point Recursion is a technique that leads to elegant solutions to problems that are difficult to program using simple loops.

Suppose you wish to print all permutations of a string. For example, for a string abc, its permutations are abc, acb, bac, bca, cab, and cba. How do you solve this problem? There are several ways to do so. An intuitive and effective solution is to use recursion.

The classic Eight Queens puzzle is to place eight queens on a chessboard such that no two queens attack each other (i.e., no two queens are on the same row, same column, or same diagonal), as shown in Figure 17.1. How do you write a program to solve this problem? There are several ways to solve this problem. An intuitive and effective solution is to use recursion.

![](img/ee1edca5e149dc7b6a059a942086b278_650_0.png)

FIGURE 17.1 The Eight Queens problem can be solved using recursion.

To use recursion is to program using recursive functions—functions that invoke themselves. Recursion is a useful programming technique. In some cases, it enables you to develop a natural, straightforward, simple solution to an otherwise difficult problem. This chapter introduces the concepts and techniques of recursive programming and illustrates by examples how to “think recursively.”

### 17.2 Example: Factorials

> Key Point A recursive function is one that invokes itself.

Many mathematical functions are defined using recursion. We begin with a simple example that illustrates recursion.

The factorial of a number n can be recursively defined as follows:

```
0! = 1;
n! = n × (n - 1)!; n > 0
```

How do you find n! for a given n? It is easy to find 0! because you know that 0! is 1 and 1! is 1 × 0!. Assuming you know that (n - 1)!, n! can be obtained immediately using n × (n - 1)!. Thus, the problem of computing n! is reduced to computing (n - 1)!. When computing (n - 1)!, you can apply the same idea recursively until n is reduced to 0.

Let factorial(n) be the function for computing n!. If you call the function with n = 0, it immediately returns the result. The function knows how to solve the simplest case, which is referred to as the base case or the stopping condition. If you call the function with n > 0, it reduces the problem into a subproblem for computing the factorial of n - 1. The subproblem is essentially the same as the original problem but is simpler or smaller than the original. Because the subproblem has the same property as the original, you can call the function with a different argument, which is referred to as a recursive call.

The recursive algorithm for computing factorial(n) can be simply described as follows:

```cpp
if (n == 0)
    return 1;
else
    return n * factorial(n - 1);
```

A recursive call can result in many more recursive calls, because the function is dividing a subproblem into new subproblems. For a recursive function to terminate, the problem must eventually be reduced to a stopping case. At this point the function returns a result to its caller. The caller then performs a computation and returns the result to its own caller. This process continues until the result is passed back to the original caller. The original problem can now be solved by multiplying n by the result of factorial(n - 1).

Listing 17.1 is a complete program that prompts the user to enter a nonnegative integer and displays the factorial for the number.

### LISTING 17.1 ComputeFactorial.cpp

```cpp
#include <iostream>
using namespace std;

// Return the factorial for a specified index
int factorial(int);

int main()
{
  // Prompt the user to enter an integer
  cout << "Please enter a non-negative integer: ";
  int n;
  cin >> n;

  // Display factorial
  cout << "Factorial of " << n << " is " << factorial(n);

  return 0;
}

// Return the factorial for a specified index
int factorial(int n)
{
  if (n == 0) // Base case
    return 1;
  else
    return n * factorial(n - 1); // Recursive call
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_651_0.png)

The factorial function (lines 21–27) is essentially a direct translation of the recursive mathematical definition for the factorial into C++ code. The call factorial is recursive because it calls itself. The parameter passed to factorial is decremented until it reaches the base case of 0.

You see how to write a recursive function. How does recursion work? Figure 17.2 illustrates the execution of the recursive calls, starting with n = 4. The use of stack space for recursive calls is shown in Figure 17.3.
