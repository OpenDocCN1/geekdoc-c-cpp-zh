
## DISPLAY 4.14 Local, Global, and Block Scope

## Block Scope Revisited

```
1 #include <iostream>
2 using namespace std;
3
4 const double GLOBAL_CONST = 1.0;
5
6 int function1(int param);
7
8 int main()
9 {
10 int x;
11 double d = GLOBAL_CONST;
12
13 for (int i = 0; i < 10; i++)
14 {
15 x = function1(i);
16 }
17 return 0;
18 }
19
20 int function1(int param)
21 {
22 double y = GLOBAL_CONST;
23 ...
24 return 0;
25 }
```

Local and Global scope are examples of Block scope. A variable can be directly accessed only within its scope.

Block scope: Variable i has scope from lines 13-16

Local scope to main: Variable x has scope from 10-18 and variable d has scope from lines 11-18

Global scope: The constant GLOBAL_CONST has scope from lines 4-25 and the function function1 has scope from lines 6-25

Local scope to function1: Variable param has scope from lines 20-25 and variable y has scope from lines 22-25

lost when the function exits and y goes out of scope because the variable y is destroyed. A repeat call to function1 will not recall the previous value of y, but rather a new y will be created.

In addition to block scope there is also namespace scope and class scope. Class scope is discussed in Chapter 10 and namespace scope in Chapter 12. C++ also defines function prototype scope, which refers to the line of scope for parameters defined in a function prototype. Finally, C++ supports function scope, which is used for labels. Labels are a remnant from the C language and are used with goto statements. Their use is generally shunned because they can result in logic that is difficult to follow, whereas the same task can be performed by loops in an understandable fashion.

## Namespaces Revisited

Thus far, we have started all of our programs with the following two lines:

```
#include <iostream>
using namespace std;
```

However, the start of the file is not always the best location for the line `using namespace std;`

We will eventually be using more namespaces than just std. In fact, we may be using different namespaces in different function definitions. If you place the directive `using namespace std;` inside the brace { that starts the body of a function definition, then the using directive applies to only that function definition. This will allow you to use two different namespaces in two different function definitions, even if the two function definitions are in the same file and even if the two namespaces have some name(s) with different meanings in the two different namespaces.

Placing a using directive inside a function definition is analogous to placing a variable declaration inside a function definition. If you place a variable definition inside a function definition, the variable is local to the function; that is, the meaning of the variable declaration is confined to the function definition. If you place a using directive inside a function definition, the using directive is local to the function definition; in other words, the meaning of the using directive is confined to the function definition.

It will be some time before we use any namespace other than std in a using directive, but it will be good practice to start placing these using directives where they should go. In Display 4.15 we have rewritten the program in Display 4.12 with the using directives where they should be placed. The program in Display 4.15 will behave exactly the same as the one in Display 4.12. In this particular case, the difference is only one of style, but when you start to use more namespaces, the difference will affect how your programs perform.

## DISPLAY 4.15 Using Namespaces (part 1 of 2)

```cpp
1 //Computes the area of a circle and the volume of a sphere.
2 //Uses the same radius for both calculations.
3
4 #include <iostream>
5 #include <cmath>
6
7 const double PI = 3.14159;
8
9 double area(double radius);
10 //Returns the area of a circle with the specified radius.
11
12 double volume(double radius);
//Returns the volume of a sphere with the specified radius.
```

## DISPLAY 4.15 Using Namespaces (part 2 of 2)

```
int main( )
{
   using namespace std;

   double radius_of_both, area_of_circle, volume_of_sphere;

   cout << "Enter a radius to use for both a circle\n"
        << "and a sphere (in inches): ";
   cin >> radius_of_both;

   area_of_circle = area(radius_of_both);
   volume_of_sphere = volume(radius_of_both);

   cout << "Radius = " << radius_of_both << " inches\n"
        << "Area of circle = " << area_of_circle
        << " square inches\n"
        << "Volume of sphere = " << volume_of_sphere
        << " cubic inches\n";

   return 0;
}

double area(double radius)
{
   using namespace std;
   return (PI * pow(radius, 2));
}

double volume(double radius)
{
   using namespace std;
   return ((4.0/3.0) * PI * pow(radius, 3));
}
```

> The sample dialogue for this program would be the same as the one for the program in Display 4.12.

## SELF-TEST EXERCISES

- 20. If you use a variable in a function definition, where should you declare the variable? In the function definition? In the main part of the program? Any place that is convenient?

- 21. Suppose a function named Function1 has a variable named sam declared within the definition of Function1, and a function named Function2 also has a variable named sam declared within the definition of Function2. Will the program compile (assuming everything else is correct)? If the program will compile, will it run (assuming that everything is else is correct)? If it runs, will it generate an error message when run (assuming everything else is correct)? If it runs and does not produce an error message when run, will it give the correct output (assuming everything else is correct)?

- 22. The following function is supposed to take as arguments a length expressed in feet and inches and return the total number of inches in that many feet and inches. For example, total_inches(1,2) is supposed to return 14, because 1 foot and 2 inches is the same as 14 inches. Will the following function perform correctly? If not, why not?

```
double total_inches(int feet, int inches)
{
    inches = 12 * feet + inches;
    return inches;
}
```

- 23. Write a function declaration and function definition for a function called read_filter that has no parameters and that returns a value of type double. The function read_filter prompts the user for a value of type double and reads the value into a local variable. The function returns the value read provided this value is greater than or equal to zero and returns zero if the value read is negative.

## PROGRAMMING EXAMPLE The Factorial Function

Display 4.16 contains the function declaration and definition for a commonly used mathematical function known as the factorial function. In mathematics texts, the factorial function is usually written n! and is defined to be the product of all the integers from 1 to n. In traditional mathematical notation, you can define n! as follows:

```
n! = 1 x 2 x 3 x ... x n
```

In the function definition we perform the multiplication with a while loop. Note that the multiplication is performed in the reverse order to what you might expect. The program multiplies by n, then n - 1, then n - 2, and so forth.

## DISPLAY 4.16 Factorial Function

### Function Declaration

```
int factorial(int n);
//Returns factorial of n.
//The argument n should be nonnegative.
```

### Function Definition

```
int factorial(int n)
{
    int product = 1;
    while (n > 0)
    {
        product = n * product;
        n--;
    }
    return product;
}
```

The function definition for factorial uses two local variables: product, which is declared at the start of the function body, and the formal parameter n. Since a formal parameter is a local variable, we can change its value. In this case we change the value of the formal parameter n with the decrement operator n--. (The decrement operator was discussed in Chapter 2.)

Each time the body of the loop is executed, the value of the variable product is multiplied by the value of n, and then the value of n is decreased by one using n--. If the function factorial is called with 3 as its argument, then the first time the function body is executed the value of product is 3, the next time the loop body is executed the value of product is 3 * 2, the next time the value of product is 3 * 2 * 1, and then the while loop ends. Thus, the following will set the variable x equal to 3 * 2 * 1:

```
x = factorial(3);
```

Notice that the local variable product is initialized to the value 1 when the variable is declared. (This way of initializing a variable when it is declared was introduced in Chapter 2.) It is easy to see that 1 is the correct initial value for the variable product. To see that this is the correct initial value for product, note that after executing the body of the while loop the first time, we want the value to be equal to the (original) value of the formal parameter n; if product is initialized to 1, then this will be what happens.
