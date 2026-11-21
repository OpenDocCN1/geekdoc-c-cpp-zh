
## DISPLAY 4.12 A Global Named Constant (part 1 of 2)

```
//Computes the area of a circle and the volume of a sphere.
//Uses the same radius for both calculations.
#include <iostream>
#include <cmath>
using namespace std;

const double PI = 3.14159;

double area(double radius);
//Returns the area of a circle with the specified radius.
double volume(double radius);
//Returns the volume of a sphere with the specified radius.

int main()
{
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
    return (PI * pow(radius, 2));
}

double volume(double radius)
{
    return ((4.0/3.0) * PI * pow(radius, 3));
}
```

## DISPLAY 4.12 A Global Named Constant (part 2 of 2)

### Sample Dialogue

```
Enter a radius to use for both a circle
and a sphere (in inches): 2
Radius = 2 inches
Area of circle = 12.5664 square inches
Volume of sphere = 33.5103 cubic inches
```

a circle and the volume of a sphere with that radius. The programmer who wrote that program looked up the formulas for computing those quantities and found the following:

area = π × (radius)²
volume = (4/3) × π × (radius)³

Both formulas include the constant π, which is approximately equal to 3.14159. The symbol π is the Greek letter called “pi.” In previous programs we have used the following declaration to produce a named constant called PI to use when we convert such formulas to C++ code:

```
const double PI = 3.14159;
```

In the program in Display 4.12 we use the same declaration but place it near the beginning of the file so that it defines a global named constant that can be used in all the function bodies.

The compiler allows you wide latitude with regard to where you place the declarations for your global named constants, but to aid readability you should place all your include directives together, all your global named constant declarations together in another group, and all your function declarations together. We will follow standard practice and place all our global named constant declarations after our include directives and before our function declarations.

Placing all named constant declarations at the start of your program can aid readability even if the named constant is used by only one function. If the named constant might need to be changed in a future version of your program, it will be easier to find if it is at the beginning of the program. For example, placing the constant declaration for the sales tax rate at the beginning of an accounting program will make it easy to revise the program should the tax rate increase.

It is possible to declare ordinary variables, without the const modifier, as global variables, which are accessible to all function definitions in the file. This is done the same way that it is done for global named constants,

![](img/5a11fc34633840a56950175c34ea4b9c_253_0.png)

except that the modifier `const` is not used in the variable declaration. However, there is seldom any need to use such global variables. Moreover, global variables can make a program harder to understand and maintain, so we will not use any global variables. Once you have had more experience designing programs, you may choose to occasionally use global variables.

## Call-by-Value Formal Parameters Are Local Variables

Formal parameters are more than just blanks that are filled in with the argument values for the function. Formal parameters are actually variables that are local to the function definition, so they can be used just like a local variable that is declared in the function definition. Earlier in this chapter we described the call-by-value mechanism that handles the arguments in a function call. We can now define this mechanism for "plugging in arguments" in more detail. When a function is called, the formal parameters for the function (which are local variables) are initialized to the values of the arguments. This is the precise meaning of the phrase "plugged in for the formal parameters" that we have been using. Typically, a formal parameter is used only as a kind of blank, or place holder, that is filled in by the value of its corresponding argument; occasionally, however, a formal parameter is used as a variable whose value is changed. In this section we will give one example of a formal parameter used as a local variable.

The program in Display 4.13 is the billing program for the law offices of Dewey, Cheatham, and Howe. Notice that, unlike other law firms, the firm of Dewey, Cheatham, and Howe does not charge for any time less than a quarter of an hour. That is why it's called "the law office with a heart." If they work for 1 hour and 14 minutes, they only charge for 4 quarter hours, not 5 quarter hours as other firms do; so you would pay only $600 for the consultation.

## DISPLAY 4.13 Formal Parameter Used as a Local Variable (part 1 of 2)

//Law office billing program.
#include <iostream>
using namespace std;

const double RATE = 150.00; //Dollars per quarter hour.

double fee(int hours_worked, int minutes_worked);
//Returns the charges for hours_worked hours and
//minutes_worked minutes of legal services.

int main( )
{
   int hours, minutes;
   double bill;
```

## DISPLAY 4.13 Formal Parameter Used as a Local Variable (part 2 of 2)

```
16     cout << "Welcome to the offices of\n"
17         << "Dewey, Cheatham, and Howe.\n"
18     << "The law office with a heart.\n"
19     << "Enter the hours and minutes:"
20     << " of your consultation.\n";
21     cin >> hours >> minutes;
22
23     bill = fee(hours, minutes);

24     cout.setf(ios::fixed);
25     cout.setf(ios::showpoint);
26     cout.precision(2);
27     cout << "For " << hours << " hours and " << minutes
28         << " minutes, your bill is $" << bill << endl;
29
30     return 0;
31 }
32
33 double fee(int hours_worked, int minutes_worked)
34 {
35     int quarter_hours;
36
37     minutes_worked = hours_worked * 60 + minutes_worked;
38     quarter_hours = minutes_worked/15;
39     return (quarter_hours * RATE);
40 }
```

> The value of minutes
> is not changed by the
> call to fee.

> minutes_worked is
> a local variable
> initialized to the
> value of minutes.

### Sample Dialogue

```
Welcome to the offices of
Dewey, Cheatham, and Howe.
The law office with a heart.
Enter the hours and minutes of your consultation:
2 45
For 2 hours and 45 minutes, your bill is $1650.00
```

Notice the formal parameter minutes_worked in the definition of the function fee. It is used as a variable and has its value changed by the following line, which occurs within the function definition:

```
minutes_worked = hours_worked * 60 + minutes_worked;
```

Formal parameters are local variables just like the variables you declare within the body of a function. However, you should not add a variable

> Do not add a
> declaration for a
> formal parameter

declaration for the formal parameters. Listing the formal parameter minutes_worked in the function declaration also serves as the variable declaration. The following is the wrong way to start the function definition for fee as it declares minutes_worked twice:

```
double fee(int hours_worked, int minutes_worked)
{
    int quarter_hours;
    int minutes_worked;
    ...
}
```

## Block Scope

The scope of a local variable refers to the part of a program that can directly access that variable and is sometimes referred to as local scope. Similarly, global identifiers declared at the beginning of your program, outside the body of all the functions, are sometimes referred to as having global scope. Despite their differences, local and global identifiers are really examples of block scope described in Chapter 3. A block is some C++ code enclosed in braces, with the exception of the “global block,” which is an implied outermost block that encompasses all code. The scope rule states that identifiers declared within their block are local to that block and accessible only from the point they are defined to the end of their block. Blocks are commonly nested. For example, the braces of the main function define a block and a for loop inside main defines a nested block.

The program outlined in Display 4.14 doesn’t compute anything interesting but illustrates the scope of identifiers declared in different blocks. In this example, the constant GLOBAL_CONST has global scope, along with the functions function1 and main, because they are declared outside the body of all functions. This allows us to access GLOBAL_CONST from both main and function1.

The main function declares the variables x and d that are local to main. Their scope extends to the end of main’s block. Similarly, the function function1 has a parameter param and a local variable y that have scope extending to the end of function1. Neither of these variables is directly accessible from outside their scope. The scope of local variables and parameters really uses the same rule of block scope, but in this case the block refers to the function in which the variables or parameters are declared.

The for loop in Display 4.14 illustrates the scope of a nested block. The variable i is declared inside the for loop and thus only has scope to the end of the loop block. Attempts to reference i anywhere outside its scope, even if we are still inside main (for example, on line 17) would result in a compiler error.

You can think of variables as being created when their scope begins and destroyed when their scope ends. For example, the local variable y in Display 4.14 is created and initialized to GLOBAL_CONST every time function1 is called. If code on line 23 changed the value stored in y, then these changes would be
