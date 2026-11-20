
int j;
for (j=0; j < 100; j++)
{
...
if ( doneWithIteration ) continue; // Skip to the next iteration
...
}

When the continue statement is executed, control passes to the next iteration of the loop. In a while or do loop, the control expression is evaluated for the next iteration. In a for loop, the iteration (third) expression is evaluated and then the control (second) expression is evaluated. Coding a continue statement that is not enclosed by a loop causes a compiler error.

## Comma Expression

A comma expression consists of two or more expressions separated by commas:

```
expression1, expression2, ..., expressionN
```

The expressions are evaluated in order from left to right and the value of the entire expression is the value of the right-most sub-expression.

The principal use of the comma operator is to initialize and update multiple loop variables in a for statement. As the loop in the following example iterates, j goes from 0 to MAX-1 and k goes from MAX-1 to 0:

```
for ( j=0, k=MAX-1; j < MAX; j++, k--)
```

```
{
    // Do something
}
```

When a comma expression is used in a for loop, only the side effects of evaluating the sub-expressions (initializing and incrementing or decrementing j and k in the preceding example) are important. The value of the comma expression is discarded.

## switch

A switch branches to different statements based on the value of an integer expression.

The form of a switch statement is shown here:

```
switch ( integer_expression )
{
case value1:
statement
break;
case value2:
statement
break;
default:
    statement
    break;
}
```

In a slight inconsistency with the rest of C, each case may have multiple statements without the requirement of a compound statement.

value1, value2, ... must be either integers, character constants, or constant expressions that evaluate to an integer. (In other words, they must be reducible to an integer at compile time.) Duplicate cases with the same integer are not allowed.

When a switch statement is executed, integer_expression is evaluated and the switch compares the result with the integer case labels. If a match is found, execution jumps to the statement after the matching case label. Execution continues in sequence until either a break statement or the end of the switch is encountered. A break causes the execution to jump out to the first statement following the switch.

A break statement is not required after a case. If it is omitted, execution falls through to the following case. If you see the break omitted in existing code, it can be either a mistake (it is an easy one to make) or intentional (if the coder wanted a case and the following case to execute the same code).

If integer_expression doesn't match any of the case labels, execution jumps to the statement following the optional default: label, if one is present. If there is no match and no default:, the switch does nothing, and execution continues with the first statement after the switch.

## goto

C provides a goto statement:

```
goto label;
```

When the goto is executed, control is unconditionally transferred to the statement marked with label:

label: statement

```
label: statement
```

- Labels are not executable statements; they just mark a point in the code.
- The rules for naming labels are the same as the rules for naming variables and functions.
- Labels always end with a colon.

Using goto statements with abandon can lead to tangled, confusing code (often referred to as spaghetti code). The usual boilerplate advice is “Don’t use goto statements.” Despite this, goto statements are useful in certain situations, such as breaking out of nested loops (a break statement only breaks out of the innermost loop):

```
for ( i=0; i < MAX_I; i++ )
    for ( j=0; j < MAX_J; j++ )
    {
        ...
        if ( finished ) goto moreStuff;
    }

moreStuff: statement   // more statements
```

### Note

Whether to use goto statements is one of the longest running debates in computer science. For a summary of the debate, see http://david.tribble.com/text/goto.html.

## Functions

Functions typically have the following form:

```
returnType functionName( arg1Type arg1, ..., argNType argN )
{
    statements
}
```

An example of a simple function looks like this:

```
float salesTax( float purchasePrice, float taxRate )
{
    float tax = purchasePrice * taxRate;
    return tax;
}
```

A function is called by coding the function name followed by a parenthesized list of expressions, one for each of the function's arguments. Each expression type must match the type declared for the corresponding function argument. The following example shows a simple function call:

```
float carPrice = 20000.00;
float stateTaxRate = 0.05;

float carSalesTax = salesTax( carPrice, stateTaxRate );
```

When the line with the function call is executed, control jumps to the first statement in the function body. Execution continues until a return statement is encountered or the end of the function is reached. Execution then returns to the calling context. The value of the function expression in the calling context is the value set by the return statement.

> **Note**
> 
> Functions are not required to have any arguments or to return a value. Functions that do not return a value are typed void:
> 
> `void FunctionThatReturnsNothing( int arg1 )`
> 
> You may omit the return statement from a function that does not return a value.
> 
> Functions that don't take any arguments are indicated by using empty parentheses for the argument list:
> 
> `int FunctionWithNoArguments()`

Functions are sometimes executed solely for their side effects. This function prints out the sales tax, but changes nothing in the program's state:

```
void printSalesTax ( float purchasePrice, float taxRate )
{
    float tax = purchasePrice * taxRate;
    printf( "The sales tax is: %.2f\n", tax );
}
```

C functions are call by value. When a function is called, the expressions in the argument list of the calling statement are evaluated and their values are passed to the function. A function cannot directly change the value of any of the variables in the calling context. This function has no effect on anything in the calling context:

```
void salesTax( float purchasePrice, float taxRate, float carSalesTax )
{
    // Changes the local variable calculateTax but not the value of
    // the variable in the calling context
    carSalesTax = purchasePrice * taxRate;
    return;
}
```

To change the value of a variable in the calling context, you must pass a pointer to the variable and use that pointer to manipulate the variable's value:

```
void salesTax( float purchasePrice, float taxRate, float *carSalesTax)
{
    *carSalesTax = purchasePrice * taxRate; // this will work
    return;
}
```

> **Note**
> 
> The preceding example is still call by value. The value of a pointer to a variable in the calling context is passed to the function. The function then uses that pointer (which it doesn't alter) to set the value of the variable it points to.

## Declaring Functions

When you call a function, the compiler needs to know the types of the function’s arguments and return value. It uses this information to set up the communication between the function and its caller. If the code for the function comes before the function call (in the source code file), you don’t have to do anything else. If the function is called after the function call or in a different file, you must declare the function before you use it.

A function declaration repeats the first line of the function, with a semicolon added at the end:

```
void printSalesTax( float purchasePrice, float taxRate );
```

It is a common practice to put function declarations in a header file. The header file is then included (see the next section) in any file that uses the function.

> Note
> 
> Forgetting to declare functions can lead to insidious errors. If you call a function that is coded in another file (or in the same file after the function call), and you don’t declare the function, neither the compiler nor the linker will complain. But the function will receive garbage for any floating-point argument and return garbage if the function’s return type is floating-point.

## Preprocessor

When C (and Objective-C) code files are compiled, they are first sent through an initial program, called the preprocessor, before being sent to the compiler proper. Lines that begin with a # character are directives to the preprocessor. Using preprocessor directives you can:

- Import the text of a file into one or more other files at a specified point.
- Create defined constants.
- Conditionally compile code (compile or omit statement blocks depending on a condition).

## Including Files

The following line:

```
#include "HeaderFile.h"
```

causes the preprocessor to include the text of the file HeaderFile.h into the file being compiled at the point of the #include line. The effect is the same as if you had used a text editor to copy and paste the text from HeaderFile.h into the file being compiled.

If the included filename is enclosed in quotations (""):

```
#include "HeaderFile.h"
```

the preprocessor will look for HeaderFile.h in the same directory as the file being compiled, then in a list of locations that you can supply as arguments to the compiler, and finally in a series of system locations.
