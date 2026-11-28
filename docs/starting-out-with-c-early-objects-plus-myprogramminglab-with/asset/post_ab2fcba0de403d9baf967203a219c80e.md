
## Program 14-1 (continued)

```cpp
// Function prototype
void message(int);

int main()
{
 message(3);
 return 0;
}

//***************************************************************
// Definition of function message. If the value in times *
// is greater than 0, the message is displayed and the *
// function is recursively called with the argument *
// times - 1. *
//***************************************************************
void message(int times)
{
 if (times > 0)
 {
 cout << "Message " << times << "\n";
 message(times - 1);
 }
}
```

## Program Output

```
Message 3
Message 2
Message 1
```

To further illustrate the inner workings of this recursive function, let's look at another version of the program. In Program 14-2, a message is displayed each time the function is entered, and another message is displayed just before the function returns.

Recursive functions work by breaking a complex problem down into subproblems of the same type. This breaking down process stops when it reaches a base case, that is, a subproblem that is simple enough to be solved directly. For example, in the recursive message function of the preceding examples, the base case is when the parameter times is 0.

## Program 14-2

```cpp
// This program demonstrates a simple recursive function.
#include <iostream>
using namespace std;

// Function prototype
void message(int);

int main()
{
    message(3);
    return 0;
}

/**********************************************************************
 * Definition of function message. If the value in times *
 * is greater than 0, the message is displayed and the *
 * function is recursively called with the argument *
 * times - 1. *
 **********************************************************************/
void message(int times)
{
    cout << "Message " << times << "\n";
    if (times > 0)
        message(times - 1);
    cout << "Message " << times << " is returning.\n";
}
```

## Program Output

```
Message 3
Message 2
Message 1
Message 0
Message 0 is returning.
Message 1 is returning.
Message 2 is returning.
Message 3 is returning.
```

You should consider the use of recursion when there is a way to express the solution of a problem in terms of solutions of simpler, or smaller, problems of the same type. As an example, one can envision sorting a long list of names by splitting the list into two sublists and assigning the two sublists to two different people to sort. Once the sublists are sorted, they can be merged into a sorted version of the original list by a suitable collating process. In this case, the problems of sorting the sublists are the simpler problems of the same type, and the base cases occur when the sublists consist of a single name.

Let's look at a simple example of recursion that performs a useful task. The function frequency counts the number of times a specific character appears in a string.

```cpp
int frequency(char ch, string inputString, int position)
{
    if (position == inputString.length()) //base case
        return 0;
    if (inputString[position] == ch)
        return 1 + frequency(ch, inputString, position+1);
    else
        return frequency(ch, inputString, position+1);
}
```

The function's parameters are

- ch: the character to be searched for and counted
- inputString: the string to be searched
- position: the starting subscript for the search

The first if statement determines whether the base case, that is, the end of the string, has been reached:

```cpp
if (position == inputString.length())
    return 0;
```

If the end of the string has been reached, the function returns 0, indicating there are no more characters to count. Otherwise, the following if statement is executed:

```cpp
if (inputString[position] == ch)
    return 1 + frequency(ch, inputString, position+1);
else
    return frequency(ch, inputString, position+1);
```

If inputString[position] is the search character, the function performs a recursive call. The return statement returns 1 + the number of times the search character appears in the string, starting at position + 1. If inputString[position] is not the search character, a recursive call is made to search the remainder of the string. Program 14-3 demonstrates the program.

## Program 14-3

```cpp
// This program demonstrates a recursive function for
// counting the number of times a character appears
// in a string.
#include <iostream>
#include <string>
using namespace std;

// Function prototype
int frequency(char ch, string inputString, int pos);

int main()
{
    string inputString = "abcdddef";
    cout << "The letter d appears "
         << frequency('d', inputString, 0) << " times.\n";
    return 0;
}
```

## Program 14-3 (continued)

```cpp
19 //**************************************************************
20 // Function frequency. This recursive function *
21 // counts the number of times the character *
22 // ch appears in inputString. The search begins *
23 // at index position in the string. *
24 //**************************************************************
25 int frequency(char ch, string inputString, int position)
26 {
27   if (position == inputString.length()) //base case
28     return 0;
29   if (inputString[position] == ch)
30     return 1 + frequency(ch, inputString, position+1);
31   else
32     return frequency(ch, inputString, position+1);
33 }
```

## Program Output

The letter d appears 4 times.

## Direct and Indirect Recursion

The examples we have discussed so far show recursive functions that directly call themselves. This is known as direct recursion. There is also the possibility of creating indirect recursion in a program. This occurs when function A calls function B, which in turn calls function A. There can even be several functions involved in the recursion. For example, function A could call function B, which could call function C, which calls function A.

## Checkpoint

- 14.1 What is a recursive function’s base case?
- 14.2 What happens if a recursive function does not handle base cases correctly?
- 14.3 What will the following program display?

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
```

```cpp
void showMe(int arg)
{
    if (arg < 10)
        showMe(++arg);
    else
        cout << arg << endl;
}
```

- 14.4 What is the difference between direct and indirect recursion?

## 14.2 The Recursive Factorial Function

**CONCEPT:** The recursive factorial function accepts an argument and calculates its factorial. Its base case is when the argument is 0.

Let's use an example from mathematics to examine an application of recursion. In mathematics, the notation n! represents the factorial of the number n. The factorial of an integer n is defined as

```
n! = 1 x 2 x 3 x ... x n; if n > 0
   = 1;       if n = 0
```

The rule states that when n is greater than 0, its factorial is the product of all the positive integers from 1 up to n. For instance, 6! can be calculated as 1 x 2 x 3 x 4 x 5 x 6. The rule also specifies the base case: the factorial of 0 is 1.

We can define the factorial of a number using recursion as follows:

```
factorial(n) = n x factorial(n - 1) if n > 0
             = 1;                   if n = 0
```

The C++ implementation of this recursive definition is

```cpp
int factorial(int num)
{
    if (num == 0) // base case
        return 1;
    else
        return num * factorial(num - 1);
}
```

Consider a program that displays the value of 3! with the following statement:

```cpp
cout << factorial(3) << endl;
```

The first time the function is called, num is set to 3. The if statement will execute the following line:

```cpp
return num * factorial(num - 1);
```

Although this is a return statement, it does not immediately return. Before the return value can be determined, the value of factorial(num - 1) must be determined. The function is called recursively until the fourth call, in which the num parameter will be set to zero. The diagram in Figure 14-3 illustrates the value of num and the return value during each call of the function.
