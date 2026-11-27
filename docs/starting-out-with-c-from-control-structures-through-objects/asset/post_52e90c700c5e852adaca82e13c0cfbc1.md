
## Example: Using Recursion to Count Characters

Let's look at another simple example of recursion. The following function counts the number of times a specific character appears in a string. The line numbers are from Program 19-4, which we will examine momentarily.

```cpp
int numChars(char search, string str, int subscript)
{
   if (subscript >= str.length())
   {
      // Base case: The end of the string is reached.
      return 0;
   }
   else if (str[subscript] == search)
   {
      // Recursive case: A matching character was found.
      // Return 1 plus the number of times the search
      // character appears in the rest of the string.
      return 1 + numChars(search, str, subscript+1);
   }
   else
   {
      // Recursive case: A character that does not match the
      // search character was found. Return the number of times
      // the search character appears in the rest of the string.
      return numChars(search, str, subscript+1);
   }
}
```

The function's parameters are

- search: The character to be searched for and counted
- str: A string object containing the string to be searched
- subscript: The starting subscript for the search

When this function examines a character in the string, three possibilities exist:

- The end of the string has been reached. This is the base case because there are no more characters to search.
- A character that matches the search character is found. This is a recursive case because we still have to search the rest of the string.
- A character that does not match the search character is found. This is also a recursive case because we still have to search the rest of the string.

Let's take a closer look at the code. The first if statement, in line 31, determines whether the end of the string has been reached:

```cpp
if (subscript >= str.length())
```

Reaching the end of the string is the base case of the problem. If the end of the string has been reached, the function returns 0, indicating that 0 matching characters were found.

Otherwise, the following else if clause, in lines 36 through 42, is executed:

```cpp
else if (str[subscript] == search)
{
 // Recursive case: A matching character was found.
 // Return 1 plus the number of times the search
 // character appears in the rest of the string.
 return 1 + numChars(search, str, subscript+1);
 }
```

If str[subscript] contains the search character, then we have found one matching character. But because we have not reached the end of the string, we must continue to search the rest of the string for more matching characters. So, at this point the function performs a recursive call. The return statement returns 1 plus the number of times the search character appears in the string, starting at subscript+1. In essence, this statement returns 1 plus the number of times the search character appears in the rest of the string.

Finally, if str[subscript] does not contain the search character, the following else clause in lines 33 through 49 is executed:

```cpp
else
{
 // Recursive case: A character that does not match the
 // search character was found. Return the number of times
 // the search character appears in the rest of the string.
 return numChars(search, str, subscript+1);
 }
```

The return statement in line 48 makes a recursive call to search the remainder of the string. In essence, this code returns the number of times the search character appears in the rest of the string. Program 19-4 demonstrates the function.

## Program 19-4

```cpp
// This program demonstrates a recursive function for counting
// the number of times a character appears in a string.
#include <iostream>
#include <string>
using namespace std;
// Function prototype
int numChars(char, string, int);
int main()
{
 string str = "abcdddef";
 // Display the number of times the letter
 // 'd' appears in the string.
 cout << "The letter d appears "
 << numChars('d', str, 0) << " times.\n";
 return 0;
}
```

### Program 19-4 (continued)

```cpp
22 //***************************************************************
23 // Function numChars. This recursive function *
24 // counts the number of times the character *
25 // search appears in the string str. The search *
26 // begins at the subscript stored in subscript. *
27 //***************************************************************
28
29 int numChars(char search, string str, int subscript)
30 {
31 if (subscript >= str.length())
32 {
33 // Base case: The end of the string is reached.
34 return 0;
35 }
36 else if (str[subscript] == search)
37 {
38 // Recursive case: A matching character was found.
39 // Return 1 plus the number of times the search
40 // character appears in the rest of the string.
41 return 1 + numChars(search, str, subscript+1);
42 }
43 else
44 {
45 // Recursive case: A character that does not match the
46 // search character was found. Return the number of times
47 // the search character appears in the rest of the string.
48 return numChars(search, str, subscript+1);
49 }
50 }
```

### Program Output

The letter d appears 4 times.

## Direct and Indirect Recursion

The examples we have discussed so far show recursive functions that directly call themselves. This is known as *direct recursion*. There is also the possibility of creating *indirect recursion* in a program. This occurs when function A calls function B, which in turn calls function A. There can even be several functions involved in the recursion. For example, function A could call function B, which could call function C, which calls function A.

## Checkpoint

- 19.1 What happens if a recursive function never returns?
- 19.2 What is a recursive function's base case?
- 19.3 What will the following program display?

```cpp
#include <iostream>
using namespace std;

// Function prototype
void showMe(int arg);

int main()
{
    int num = 0;

    showMe(num);
    return 0;
}

void showMe(int arg)
{
    if (arg < 10)
        showMe(++arg);
    else
        cout << arg << endl;
}
```

- 19.4 What is the difference between direct and indirect recursion?

## 19.3 Focus on Problem Solving and Program Design: The Recursive gcd Function

**CONCEPT:** The gcd function uses recursion to find the greatest common divisor (GCD) of two numbers.

Our next example of recursion is the calculation of the greatest common divisor, or GCD, of two numbers. Using Euclid's algorithm, the GCD of two positive integers, x and y is:

- gcd(x, y) = y; if y divides x evenly
- gcd(y, x) = remainder of x/y; otherwise

The definition above states that the GCD of x and y is y if x/y has no remainder. Otherwise, the answer is the GCD of y and the remainder of x/y. Program 19-5 shows the recursive C++ implementation:

## Program 19-5

```cpp
// This program demonstrates a recursive function to calculate
// the greatest common divisor (gcd) of two numbers.
#include <iostream>
using namespace std;

// Function prototype
int gcd(int, int);
```

### Program 19-5 (continued)

```cpp
int main()
{
   int num1, num2;
   // Get two numbers.
   cout << "Enter two integers: ";
   cin >> num1 >> num2;
   // Display the GCD of the numbers.
   cout << "The greatest common divisor of " << num1;
   cout << " and " << num2 << " is ";
   cout << gcd(num1, num2) << endl;
   return 0;
}
//***************************************************************
// Definition of gcd. This function uses recursion to *
// calculate the greatest common divisor of two integers. *
// passed into the parameters x and y. *
//***************************************************************
int gcd(int x, int y)
{
   if (x % y == 0)     // Base case
      return y;
   else
      return gcd(y, x % y); // Recursive case
}
```

Program Output with Example Input Shown in Bold
Enter two integers: **49 28** [Enter]
The greatest common divisor of 49 and 28 is 7

## 19.4 Focus on Problem Solving and Program Design: Solving Recursively Defined Problems

CONCEPT: Some mathematical problems are designed for a recursive solution.

Some mathematical problems are designed to be solved recursively. One well-known example is the calculation of *Fibonacci numbers*. The Fibonacci numbers, named after the Italian mathematician Leonardo Fibonacci (born circa 1170), are the following sequence:

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, ...

Notice that after the second number, each number in the series is the sum of the two previous numbers. The Fibonacci series can be defined as
