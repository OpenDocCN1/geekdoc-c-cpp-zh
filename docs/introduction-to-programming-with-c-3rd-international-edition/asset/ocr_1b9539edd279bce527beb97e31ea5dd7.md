The recursive algorithm for computing factorial(n) can be simply described as follows:

```
```cpp
if (n == 0)
    return 1;
else
    return n * factorial(n - 1);
```
```

A recursive call can result in many more recursive calls, because the function is dividing a subproblem into new subproblems. For a recursive function to terminate, the problem must eventually be reduced to a stopping case. At this point the function returns a result to its caller. The caller then performs a computation and returns the result to its own caller. This process continues until the result is passed back to the original caller. The original problem can now be solved by multiplying n by the result of factorial(n - 1).

Listing 17.1 is a complete program that prompts the user to enter a nonnegative integer and displays the factorial for the number.

# LISTING 17.1 ComputeFactorial.cpp

```
```cpp
1 #include <iostream>
2 using namespace std;
3
4 // Return the factorial for a specified index
5 int factorial(int);
6
7 int main()
8 {
9   // Prompt the user to enter an integer
10  cout << "Please enter a non-negative integer: ";
11  int n;
12  cin >> n;
13
14  // Display factorial
15  cout << "Factorial of " << n << " is " << factorial(n);
16
17  return 0;
18 }
19
20 // Return the factorial for a specified index
21 int factorial(int n)
22 {
23   if (n == 0) // Base case
24     return 1;
25   else
26     return n * factorial(n - 1); // Recursive call
27 }
```
```

![](bbox=[0.1, 0.75, 0.8, 0.8])

The factorial function (lines 21–27) is essentially a direct translation of the recursive mathematical definition for the factorial into C++ code. The call factorial is recursive because it calls itself. The parameter passed to factorial is decremented until it reaches the base case of 0.

You see how to write a recursive function. How does recursion work? Figure 17.2 illustrates the execution of the recursive calls, starting with n = 4. The use of stack space for recursive calls is shown in Figure 17.3.