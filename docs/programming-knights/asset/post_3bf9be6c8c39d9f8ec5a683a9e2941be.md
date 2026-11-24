
you've written. Make sure to test the function you've written with a comprehensive set of test cases.

- 1) Write a function that takes in a positive integer and returns 1 if its prime and 0 otherwise. The prototype is given below. Note that the first few prime numbers are 2, 3, 5 and 7. Thus, if n is 1, your function should return 0.

```c
int isPrime(int n);
```

- 2) Write a function that converts its input parameter (a double) from a temperature in Fahrenheit to a temperature in Celsius. The prototype is given below:

```c
double convertToCelsius(double fahr);
```

- 3) Write a function that converts its input parameter (a double) from a temperature in Celsius to a temperature in Fahrenheit.

```c
double convertToFahrenheit(double fahr);
```

- 4) Write a function that calculates how many times a particular positive integer, base, divides evenly into a second positive integer, total. For example the integer 2 divides into 96 five times since 2^5 = 32 and 96 is divisible by 32, and since 2^6 = 64 and 96 is NOT divisible by 64. Use the function prototype given below:

```c
int numTimesFactor(int base, int total);
```

- 5) Write a function that takes in a single positive integer n and returns n! (n factorial). Note that n! = 1x2x3x4...xn. You may assume n ≤12. Use the function prototype given below:

```c
int factorial(int n);
```

- 6) The Fibonacci sequence is defined as follows: F(0)=0, F(1)=1, F(n)=F(n-1)+F(n-2), for all integers n > 1. Thus, the first few terms of the sequence are: 0, 1, 1, 2, 3, 5, 8, etc. Write a function that takes in a non-negative integer n and returns the nth Fibonacci number. You may assume n ≤46. Use the function prototype given below:

```c
int fibonacci(int n);
```

- 7) Write a function that takes in the coefficients a (not 0), b, and c (all doubles) to a quadratic equation and returns the smaller of the two roots (a double) as the result. You may assume that the roots of the quadratic are real. The formula for the roots of a quadratic is given below:
x = -b ± √(b² - 4ac) / 2a

- 8) Write a void function that prints out a design of a specified character in the shape of a diamond. A diamond is specified by a positive odd integer, n. The design should have n rows, where the middle row has n stars. The first and last rows have 1 star each and each row in the first half of the diamond has two more stars in it than the previous row, while each row in the second half of the diamond has two fewer stars in it than the previous row. Here is the diamond that should be printed for n = 7:

```
*
***
*****
*******
*****
***
*
```

```c
void printDiamond(char c, int n);
```

- 9) Write a function that takes in two positive integers: numProblems and maxNumber, and plays a multiplication game with numProblems multiplication problems that are randomly generated where each number in the multiplication problems are between 1 and maxNumber, inclusive. Your function should return the number of responses the user gets correct. In writing the function, assume that the random number generator has already been seeded and that you can just use the rand() function. The prototype is given below:

```c
int multGame(int numProblems, int maxNumber);
```

- 10) Write a function that takes in six integer parameters: x1, y1, r1, x2, y2 and r2, where (x1,y1) is the center of a circle with radius r1 and (x2, y2) is the center of a circle with radius r2. Your program should return the number of intersection points between the two circles. (Hint: This number will always be 0, 1 or 2.) The function prototype is included for you below:

```c
int numCross(int x1, int y1, int r1, int x2, int y2, int r2);
```

## Functions with Pass by Reference Parameters

### 14.1 Motivation for Pass by Reference

### Swapping Variables

A very common task in many computer programs is to exchange the value of two variables. For example, if x is equal to 3 and y is equal to 7, one might want to exchange those values so that x is equal to 7 and y is equal to 3 after the operation. The swap was utilized in the desk example in the if statement chapter. In that example, since we hadn't yet been introduced to functions, we performed the swap inside of function main. Since this is such a common task, we might attempt to write a function to do it:

```c
void swap(int a, int b) {
    int temp = a;
    a = b;
    b = temp;
}
```

Now, imagine a main function that calls this swap:

```c
int main() {
    int x, y = 7;
    swap(x, y);
    printf("x = %d, y = %d\n", x, y);
    return 0;
}
```

We can trace through this code. As the swap call is being made, the picture looks as follows:

| main | x | y | swap | a | b |
|---|---|---|---|---|---|
| | 3 | 7 | | 3 | 7 |

Now, as we run the swap function, we create a local variable temp and set it to 3:

| main | x | y | swap | a | b | temp |
|---|---|---|---|---|---|---|
| | 3 | 7 | | 3 | 7 | 3 |

Then, a will get set to 7, followed by b getting set to 3, by the last two lines of the swap function:

| main | x | y | swap | a | b | temp |
|---|---|---|---|---|---|---|
| | 3 | 7 | | 7 | 3 | 3 |

A swap has occurred, but not between x and y in main, but a and b in the swap function, which are separate variables. When swap finishes, the status of main is identical to when we started:

```
main
x [3]   y [7]
```

Clearly, the issue here is that when an integer parameter is passed into a function, that function does NOT have the ability to change the value of a variable from the calling function.

In order to perform the swap as we'd like, we need for the swap function to have the power to change the values in the boxes labeled x and y in main.

### A Brief Introduction to Pointers

C allows for one function to access the variables in another function through a pointer. A pointer is a type of variable that stores a memory address.

A computer's memory can be visualized as a very long numbered array of bytes. Each byte of memory is numbered with its address. Perhaps a simple analogy would be that each byte of memory is a house on a really long street. Each of these houses is numbered in order. If you ever want to retrieve a value in a house, one way you could do so is use the correct street address. This is what a pointer is—a street address directing you to where some information is stored.

However, this is not how you access or manipulate information usually. Instead, you create a variable through a declaration. Internally, when you declare a variable, what the computer does is find a “house” to store that variable. Once a house is found, it keeps a list of all the declared variables and the houses they live in. Anytime in your program you refer to a variable, it automatically goes to the contents of the house that match the address given on the main list. In some sense, you are referring to the house by who lives there. (The computer takes care of looking up where that person lives.)

What a pointer allows you to do is access a variable, without using a name for it. Instead, a pointer just stores a location in memory, and through that pointer, you are allowed to change the value of the variable stored at that location.

First, let’s go through the basic syntax of how to declare a pointer:

```c
int *p;
```

This literally says to create a variable p. The type of the variable p is a “pointer to an integer,” not just a “pointer.” p can not store a value, but it can store a memory address. Though slightly inaccurate, a good way to model this variable declaration is to give p an arrow which has the ability to point to a box that stores an integer, instead of the box itself:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_379_0.png)

Right after this declaration, p isn't pointing anywhere in particular, because it is uninitialized.

Now, let's say we have the added declaration:

```c
int a = 7;
```

Now our picture is:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_379_1.png)

One statement that is useful with pointers is to assign them a location to point. However, this statement:

```c
p = a;
```

is illegal. The type of the left-hand side is int* while type of the expression on the right is int, but the type of the variable on the left and the expression on the right in an assignment statement must match.

Instead of retrieving the value of the variable a, what we actually want to do is obtain the memory address of a. We are actually accessing memory addresses of variables all along whenever we read in a value from the keyboard into a variable. The '&' character literally translates to "address of". Thus, when this character precedes a variable, the resulting expression is equal to the memory address where that variable is stored. This indicates that the desired statement is

```c
p = &a;
```

This statement makes our picture look as follows:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_379_2.png)

Once a pointer is set to point to a variable, the pointer can be used to refer to the variable and change the value of the variable. This can be done through the "dereferencing" operator, *. In particular, the term "dereferencing" means to find the value that a pointer is referencing. In practical terms, for the picture above, the variables "a" and "*p" are identical. Both refer to the variable a.

Notice that * is used in two different ways. When we declare a pointer, we use * to denote that a variable is a pointer. But now, we see that the * allows us to dereference a pointer as well. Here is an example of what we can do:

```c
*p = 3;
```
