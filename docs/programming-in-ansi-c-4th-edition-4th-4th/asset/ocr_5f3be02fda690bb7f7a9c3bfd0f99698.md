return (x / y);

What will be the value of the following function calls*"
(a) divide (10, 2)
(b) divide (9, 2)
(c) divide (4.5, 1.5)
(d) divide (2.0, 30.0)

+   9.13 What will be the effect on the above function calls if we change the header line as follows:
+   (a) int divide (int x, int y)
+   (b) double divide (float x, float y)

```
9.14 Determine the output of the following program?
int prod( int m, int n);
main()
{
    int x = 10;
    int y = 20;
    int p, q;
    p = prod (x,y);
    q = prod (x, prod (x,z));
    printf("%d %d\n", p,q);
}
int prod( int a, int b)
{
    return (a * b);
}
```

```
9.15 What will be the output of the following program?
void test (int *a);
main ( )
{
    int x = 50;
    test ( &x);
    printf("%d\n", x);
}
void test (int *a);
{
    *a = *a + 50;
}
```

```
9.16 The function test is coded as follows:
int test (int number)
{
    int m, n = 0;
    while (number)
    {
        m = number % 10;
        if (m % 2)
        n = n + 1;
}
```

} number = number / 10;
return (n);
}

What will be the values of x and y when the following statements are executed?
int x = test (135);
int y = test (246);

+   9.17 Enumerate the rules that apply to a function call.
+   9.18 Summarize the rules for passing parameters to functions by pointers.
+   9.19 What are the rules that govern the passing of arrays to function?
+   9.20 State the problems we are likely to encounter when we pass global variables as parameters to functions.

# Programming Exercises

+   9.1 Write a function exchange to interchange the values of two variables, say x and y. Illustrate the use
+   of this function, in a calling function. Assume that x and y are defined as global variables.
+   9.2 Write a function space(x) that can be used to provide a space of x positions between two output
+   numbers. Demonstrate its application.
+   9.3 Use recursive function calls to evaluate
+   f(x) = x - x^3/3! + x^5/5! - x^7/7! +....
+   9.4 An n_order polynomial can be evaluated as follows:
+   P = (......((a_n x + a_{n-1})x + a_{n-2})x +....+a_0)
+   Write a function to evaluate the polynomial, using an array variable. Test it using a main program.
+   9.5 The Fibonacci numbers are defined recursively as follows:
+   F_0 = 1
+   F_1 = 1
+   F_i = F_{i-1} + F_{i-2}, n > 2
+   Write a function that will generate and print the first n Fibonacci numbers. Test the function for n
+   = 5, 10, and 15.
+   9.6 Write a function that will round a floating-point number to an indicated decimal place. For ex-
+   ample, the number 17.457 would yield the value 17.46 when it is rounded off to two decimal places.
+   9.7 Write a function prime that returns 1 if its argument is a prime number and returns zero otherwise.
+   9.8 Write a function that will scan a character string passed as an argument and convert all lowercase
+   characters into their uppercase equivalents.
+   9.9 Develop a top-down modular program to implement a calculator. The program should request the
+   user to input two numbers and display one of the following as per the desire of the user:
+   (a) Sum of the numbers
+   (b) Difference of the numbers
+   (c) Product of the numbers
+   (d) Division of the numbers
+   Provide separate functions for performing various tasks such as reading, calculating and display-
+   ing. Calculating module should call second level modules to perform the individual mathematical
+   operations. The main function should have only function calls.