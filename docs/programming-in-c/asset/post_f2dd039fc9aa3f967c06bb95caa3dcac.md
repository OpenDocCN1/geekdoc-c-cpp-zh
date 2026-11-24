
```
}
```

```
Result of program
911
```

The objective of Example E9x5 is to find the greatest number in an array. In the program, an array called array1 is initialized with five values as given below: int array1[] = { 8, 45, 5, 911, 2}; size is declared as 5, and a function called fung has been declared. It will pass an array and an integer to the called function. The array size has been kept open and the called function will return an integer. The next statement calls fung and passes all elements of the array and an integer 5 equal to size. The function gets the actual values and size=5. The maximum value in the array is found in the for loop and stored in maxp. The value maxp is returned to the main function and printed there. Thus, the function is called by value.

## RETURN VALUES

The return data type is declared in the function declaration in the main function or the calling function, and the declarator is indicated in the first line of the function definition. If no value is to be returned, the return data type void is specified. Void is the data type we did not discuss in Chapter 3. Void simply means NULL, or nothing. Therefore, it does not fall in any other data types such as integer or float or char.

The return value as we have seen is the result of computation in the called function. We return a value, which is stored in a data type in the calculation function. The return value means that the value thus stored in the called function is assigned or copied to a variable in the main or calling function. Therefore, to receive the result, a data type should have been declared and preferably initialized in the calling function.

The return statement can be any of the following types:

```
return (sum) ;
return v1;
return 'Z';
return 0;
return 4.0 + 3.0; etc.
```

In some examples we have returned variables whose values are known when they are returned, and in other examples we return constants. We can even return expressions. If the return statement is not present, then it means the return data type is void.

We can also have multiple return statements in a function. However, for every call, only one of the return statements will be active and only one value will be returned.

## Return Without Accompanying Expression

In the example of return statements in the above paragraph we returned some value always. C99 adds restrictions on returning from functions. In functions that return a non-void value, we are no longer permitted to use the statement.

```
return ;
```

In C89 this is allowed, but results in undefined behaviour if the caller tries to use the returned value of the function. Similarly, in functions that do not return a value, we are no longer permitted to return a value. Statements such as:

```
void returnInt() { return 1; }
```

are no longer allowed. C99 requires that compatible compilers produce warning messages or compilation errors in each of the preceding cases.

## LIBRARY FUNCTIONS

We have used the `scanf` function, which is a library function. We have only invoked the function or called the function, but where is the function declaration and function definition? We have no need to write them. That is the advantage of library functions and the C language. We do not have to do the laborious job of declaring and defining. The declaration of `scanf()` and `printf()` are in `stdio.h`. The `putch()` and `getch()` have their declarations in `conio.h`. Thus, all declarations required for library functions are in the header files. The function definitions are in separate functions with `.lib` extensions. But where are the formal arguments? The formal arguments pertaining to the declaration will be in the header files. The arguments pertaining to the declarators will be in the respective library functions. The actual arguments are enclosed within the function reference or function call; for instance

```
scanf("%d", &a);
```

Whatever is specified within the parentheses are the actual arguments. We specify the actual arguments to match the function prototype specified in the header files and get the job done very easily using the library functions.

## Type Boolean

Boolean type was indirectly defined as an integer type with macros for 'false' and 'true' as 0 and 1, respectively. Thus, logical values can be stored in integer variables, and used anywhere. This approach ('Boolean values are just integers') has been retained in all later versions of C. In C99 we define Boolean type as `_Bool`. The value of `_Bool` is limited to either 0 or 1. Here, also zero and non-zero values represent false and true respectively. C99 provides `<stdbool.h>` header file to define macros representing the type `bool` and its value. These macros replace `true` with 1, `false` with 0 and `bool` with the C99 keyword `_Bool`. Although the new keyword `_Bool` has not altered the definition of `true` and `false`, it is a convenient representation. The following program illustrates the use of Boolean operations.

On top of the program we have a C++ type comment. We include `<stdbool.h>` which defines `bool`, `true` and `false`. In C99 the native type is actually called `_Bool`, while `bool` is a standard library macro defined in `stdbool.h` (which expectedly resolves to `_Bool`). In the main function we have declared prototype for function `iseven`. Look at the way we have declared `valueseven` as type bool. After C99 we do not have to group and place all declaration in the beginning of the main function. They can be declared before use. Here, we are declaring `valueseven` as type bool and assign `iseven(a)`. Here, we call the function `iseven` and pass a value (a). So the function `iseven` receives the value in `num` and checks whether the remainder when num is divided by 2 is zero. If it is true, i.e., if the number is true it returns true to the calling function iseven. If not, and if the number is odd, it returns false. Depending upon the Boolean value received appropriate message is printed.

```
// Example E6x7
#include<stdio.h>
#include<stdbool.h>
int main(void)
{
int a;
bool iseven(int num); // function prototype
printf("enter an integer:\n ");
scanf("%d",&a);
bool valueseven = iseven(a);
if(valueseven)
printf("%d is even \n", a);
else
printf("%d is odd\n",a);
}

bool iseven(int num)
{ if(num%2==0)
{
return true; }
else
{
return false; }
}
```

Result of Program on two executions
First time
enter an integer:
55
55 is odd
Second time
Enter an integer:
88
88 is even

The result of the program confirms the correct usage of type bool and also that bool can be declared as return data type.

## SUMMARY

Structured and modular programming improves the quality of programming. A function is an important concept, which ensures clarity, modularity, and ease of development, testing and maintenance of software. C uses plenty of library functions, reducing the mundane or routine work of C programmers. This has also reduced the number of keywords or reserved words. In C we should think of programs as a collection of functions. The main function is the starting point. It calls various functions for carrying out specific tasks. Each function may call another function, which returns a value if desired by the calling function.

A function consists of three parts. The first one is the function prototype or declaration statement. The prototype specifies the return data type, function name and the list of arguments with their type within parentheses following the function name.

The second part of a function is the function reference or function call. It supplies actual arguments in the order specified in the function prototype. The actual values can be variable names or constants or even strings. There is no limit to the number of arguments.

The third part is the function definition. This can be coded anywhere in the program file. The function declarator in the first line of the function definition identifies it. The declarator is of the same form as the prototype. The arguments in the declarator match with the actual arguments, passed by the calling function as well as prototype.

A function body follows the declarator. It performs the desired operations. After it computes the result, it may return a value of any type, but can return only one value. After the return, the control passes back to the calling function from where the function was called. Some programs may not return any value. The functions body is enclosed within a pair of braces which indicates that all the statements will be executed as if they are one statement, one after the other and in the order specified.

A calling function may call a number of functions. A function may be called by a number of functions or by the same function, a number of times. Examples were given to illustrate the concept.

The library functions such as printf(), scanf() used in the program, essentially call the respective functions stored elsewhere. The prototypes are held in the header files which are included in the programs. The function definition is also stored elsewhere in the library functions.

The functions created by the user or programmer are called user-defined functions. In C there is only one type of sub-program, which is known as functions.

We also studied the new keyword _Bool implemented with macros for true and false. We looked at a program using type bool and also a function returning type bool.

Functions in C are clearly defined so as to ensure clarity and reduce errors. There is no main program in C; we have only the main function. Thus, C is a language of functions.

## REVIEW QUESTIONS

- 1. Say true or false:
  - (a) printf() is a function.
  - (b) while () is a function.
