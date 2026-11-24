
function add
- Step 1: get the value
- Step 2: add them
- Step 3: return the value to main

Thus, we have divided the problem. The program is given below:

```
/*Example E9x1*/
/* use of E9x1*/
#include<stdio.h>
int main()
{
    int a=0, b=0, sum=0;
    int add(int a, int b); /*function declaration*/
    printf("enter 2 integers\n");
    scanf("%d%d", &a, &b);
    sum=add(a, b); /*function call*/
    printf("sum of %d and %d=%d", a, b, sum);
}
/*function definition*/
int add (int c, int d) /*function declarator*/
{
    int e;
    e= c+d;
    return e;
}
```

> **Result of program**
> enter 2 integers
> 6667 4445
> sum of 6667 and 4445 =11112

The explanation as to how the program works is given below: Declaration of the function add is given on the fifth statement (seventh line). Note that the function will return an integer. Hence, the return type is defined as int. The formal arguments are defined as int a and int b. The function name is add. We cannot use a variable without declaring it, as also a function without telling the compiler about it. Note also that function declaration ends with a semicolon, similar to the declaration of any other variable. Function declaration should appear at the beginning of the calling function. It hints to the compiler that the function is going to call the function add, later in the program. If the calling function is not going to pass any arguments, then empty parentheses are to be written after the function name. The parentheses must be present in the function declaration. This happens when the function is called to perform an operation without passing arguments. In this case, if a & b are part of the called function(add) itself, then we need not pass any parameters. In such a case, the function declaration will be as follows assuming that the called function returns an integer:

```
int add ( ) ;
```

In Example E9x1, we get the values of a & b. After that we call the function add and assign the value returned by the function to an already defined int variable sum as given below:

```
sum = add ( a , b );
```

Note that add(a, b) is the function call or function reference. Here, the return type is not to be given. The types of the arguments are also not to be given. It is a simple statement without all the elements of the function declaration. However, the function name and the names of the arguments passed, if any, should be present in the function call. When the program sees a function reference or function call, it looks for and calls the function and transfers the arguments.

The function definition consists of two parts, i.e., the function declarator and function functions.

The function declarator is a replica of the function declaration. The only difference is that the declaration in the calling function will end with a semicolon and the declarator in the called function will not end with a semicolon. As in main(), the entire functions body will be enclosed within braces. The whole function can be assumed to be one program statement. This means, that all the statements within the body will be executed one after another before the program execution returns to the place in the main function from where it was called.

The important points to be noted are:

- (a) The declarator must agree totally with the declaration in the called function, i.e., the return data type, the function name, the argument type should all appear in the same order. The declarator will not end with a semicolon.

- (b) We can also give the same name as in the calling function—in declaration statement or function call—or different names to the arguments in the function declarator. Here, we have given the names c and d. What is important, however, is that the type of arguments should appear as in the declaration in the calling program. They must also appear in the same order.

- (c) At the time of execution, when the function encounters the closing brace }, it returns control to the calling program and returns to the same place at which the function was called.

In this program, we have a specific statement return (e) before the closing brace. Therefore, the program will go back to the main function with value of e. This value will be substituted as:

```
sum = (returned value)
```

Therefore, the sum gets the value which is printed in the next statement. This is how the function works.

Assume now that the program gets a & b values, gets their sum, gets c & d and gets their sum2 and then both the sums are passed to the function to get their total. The program for doing this is given below:

```
/* Example E9x2*/
/* A function called many times */
/* Include <stdio.h> */
int main()
{
    float a, b, c, d, sum1, sum2, sum3;
    float add(float a, float b); /*function declaration*/
    printf("enter 2 float numbers\n");
    scanf("%f%f", &a, &b);
    sum1 = add(a, b); /*function call*/
    printf("enter 2 more float numbers\n");
    scanf("%f%f", &c, &d);
    sum2 = add(c, d); /*function call*/
    /*function call*/
    sum3 = add(sum1, sum2);
    printf("sum of %f and %f =%f\n", a, b, sum1);
    printf("sum of %f and %f =%f\n", c, d, sum2);
    printf("sum of %f and %f =%f\n", sum1, sum2, sum3);
}
/*function definition*/
float add(float c, float d) /*function declarator*/
{
    float e;
    e = c+d;
    return e;
}
```

Result of program
enter 2 float numbers
1.5 3.7
enter more float numbers
5.6 8.9
sum of 1.500000 and 3.700000 =5.200000
sum of 5.600000 and 8.900000 =14.500000
sum of 5.200000 and 14.500000 =19.700000

We have defined sum1, sum2 and sum3 as float variables.
We are calling function add three times with the following assignment statements:
sum1 = add( a, b );
sum2 = add( c, d );
sum3 = add( sum1 , sum2 );
Thus the program goes back and forth between main & add as given below:

```
main()
add (a, b)
main()
add (c, d)
main()
add (sum1, sum2)
main()
```

Had we not used the function add, we would have to write statements pertaining to add three times in the main program. Such a program would be large and difficult to read. In this method we have code for add only once, and hence the program size is small. This is one of the reasons why functions are used.

In Example E9x2, We could add another function call by `add (10.005, 3.1125)`; This statement will also work perfectly. After the function is executed, the sum will be returned to the main function. Therefore, both variables and constants can be passed onto a function by making use of the same function declaration.

We have seen a program, which calls a function thrice. We will now discuss a problem, which calls three functions.

## Problem

A user gives a four-digit number. If the number is odd, then the number has to be reversed. If it is even, then the number is to be doubled. If it is evenly divisible by three then the digits are to be added. Now, let us write the algorithm for solving the problem.

- Step 1 : Get the number.
- Step 2 : If number is odd, call the reverse function.
- Step 3 : Else, multiply the number by 2 and hence call multiply.
- Step 4 : If number is evenly divisible by 3, call add-digits.

These are the steps. The first one, namely writing a function to multiply by 2 is simple. We will look at the other two steps now.

## Reverse

We have already seen examples of reversing the number in earlier chapters. We will use the same steps.

- Step 1 : reverse = 0
- step 2 : while ( number > 0 )
- reverse = reverse * 10 + (number % 10 )
- number = number/10
- Step 3 : return (reverse).

## ADD digits function

- Step 1 : sum = 0
- Step 2 : while number > 0
- sum = sum + (number % 10)
- number = number / 10
- Step 3 : return (sum)

Let us see how the above algorithm add digits and works.

Let us give 4321 as the number.

- Step 1 : sum = 0
- Step 2 : Iteration
- sum = 0 + modulus of (4321/10)
- = 0 + 1 = 1
- number = 4321/10 = 432

### Iteration 2

sum = 1 + modulus of (432/10)
= 1 + 2

After 4 iterations
sum =1+2+3+4

Step 3: sum is returned.

The program is given below:

```
/*Example E9x3*/
/*program to demonstrate calling
multiple functions*/
#include<stdio.h>
int main()
{
 long nummul=0;
 long num=0, rev=0, add_digit=0;
 /*good practice to initialize all variables*/
 long reverse(long num);
 long mult(long num);
 int sum_digit(long num);
 printf("Enter unsigned number\n");
 scanf("%lu", &num);
 if (num%2) /*=remainder 1*/
 {
 rev = reverse(num);
 printf("number is odd\n");
 printf("number entered=%lu\n number reversed=%lu\n", num, rev);
 }
 else
 {
 nummul=mult(num);
 printf("number is even\n");
 printf("number=%lu\n its multiple=%lu\n", num, nummul);
 }
 if (num%3 ==0)
 {
 add_digit= sum_digit(num);
 printf("number evenly divisible by 3\n");
 printf("sum of digits =%lu", add_digit);
 }
 }
 long reverse(long n)
 {
 long r=0;
 while (n>0)
 {
 r=r*10+(n%10);
```
