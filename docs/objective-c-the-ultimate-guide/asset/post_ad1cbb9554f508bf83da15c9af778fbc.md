
It is believed to be true when the conditional statement is missing. Although we may use an initialization and increment expression, Objective-C programmers prefer to use the for(;) construct to represent an endless loop.

## DECISION MAKING IN OBJECTIVE-C

The programmer must define one or more conditions to be evaluated or tested by the program, a statement or statements to be performed if the condition is discovered to be true, and optionally, further statements to be run if the condition is decided to be false.

The general shape of a common decision-making framework in most programming languages is shown below.

![](img/71198cb7d44aaff73322e67f971b537e_49_0.png)

Decision making in Objective-C.

The Objective-C programming language treats any non-zero and non-null value as true, but any zero or null value is false.

The Objective-C programming language has the following decision-making statements.

| Sr. No. | Statement and Description |
| :--- | :--- |
| 1 | if statement<br>A boolean expression is followed by one or more statements in an if statement. |
| 2 | if...else statement<br>When boolean expression is false, an optional else statement follows the if statement. |
| 3 | nested if statements<br>One if or else if statement can be used inside another if or else if statement(s). |
| 4 | switch statement<br>A switch statement checks a variable for equality against a set of values. |
| 5 | nested switch statements<br>One switch statement can be used inside another switch statement(s). |

## THE ?: OPERATOR

We discussed the conditional operator?:, which may be used to replace if...else expressions. It takes the overall shape shown below.

```
Exp1? Exp2 : Exp3 ;
```

Where Exp1, Exp2, and Exp3 are expressions. Take note of the colon's use and location.

The ? expression's value is decided as follows: Exp1 is evaluated. If it is true, Exp2 is evaluated and the value of the entire expression is determined. If Exp1 is false, Exp3 is evaluated, and its value becomes the expression's value.

## FUNCTIONS IN OBJECTIVE-C

A function in Objective-C is a collection of statements that execute a particular activity. Every Objective-C program has one C function, called main(), and even the simplest applications may declare extra functions.

We may break up our code into various functions. It is up to us how we split our code across distinct functions, but logically, each function should fulfill a particular task.

A function declaration informs the compiler about the function's name, return type, and arguments. The body of a function is specified by its definition.

In Objective-C, the function is referred to as a method.

The Objective-C base framework contains various built-in methods that our application may call. For instance, the appendString() function appends one string to another.

A method is recognized by several names, including function, subroutine, process, etc.

## CREATING A METHOD

The following is the general form of a method definition in the Objective-C programming language:

```
- (returnType) methodName:(argumentType1) argumentName1
joiningArgument2:(argumentType2) argumentName2 ....
joiningArgumentn:(argumentTypeN) argumentNameN {
    body of function
}
```

A method specification consists of a method header and a method body in the Objective-C programming language. Here are all of the components of a method:

- Return type: In Objective-C a method may return a value as its returnType. The function's data type of value is specified by return type. Some methods carry out the necessary tasks but do not return a value. The term void is used as the returnType in this scenario.
- Method name: This is the method's actual name. The method signature comprises the method name and the argument list.
- Arguments: An argument functions similarly to a placeholder. When we call a function, we pass an argument with a value. This value is known as the actual parameter or argument. A method's parameter list specifies the type, order, and the number of parameters. Arguments are optional; a method may not have any arguments.
- Joining argument: A joining argument makes it easier to read and more explicit while invoking it.
- Method body: The method body comprises statements that describe what the method performs.

Example: The following is the source code for the max() method. This function accepts two parameters, numb1 and numb2, and returns the greater of the two:

```
/* function returning max between two numbers */
- (int) max:(int) numb1 secondNumber:(int) numb2 {
/* the local variable declaration */
int result;

if (numb1 > numb2) {
    result = numb1;
} else {
    result = numb2;
}

return result;
}
```

## DECLARATIONS OF METHOD

A method declaration gives the compiler the function's name and how to invoke it. The function's actual body in Objective-C method can be specified independently.

A method declaration in Objective-C consists of the following components:

```
- (returnType) functionName:(argumentType1) argumentName1
joiningArgument2:(argumentType2) argumentName2 ....
joiningArgumentn:(argumentTypeN) argumentNameN;
```

The method declaration for the above-described function max() is as follows:

```
- (int) max:(int) numb1 andNum2:(int) numb2;
```

When defining a method in one source file and calling it in another, method declaration is a necessity. In this scenario, the function should be declared at the start of the file invoking the function.

## CALLING A METHOD

When creating an Objective-C method, we define what the function must accomplish. We must invoke that function to complete the specified operation to utilize a method.

When a program invokes a function, program control is passed to the invoked method. A called method performs a stated task and returns program control to the main program when its return statement or function-ending closing brace is reached.

To call a method, simply give the needed arguments along with the method name, and if the method returns a result, we may save it. As an example,

```
#import <Foundation/Foundation.h>
@interface SampleClass : NSObject
/* method-declaration */
- (int)max: (int) numb1 andNum2: (int) numb2;
@end

@implementation SampleClass
/* method returning max between two numbers */
- (int)max: (int) numb1 andNum2: (int) numb2 {
    /* the local variable declaration */
    int result;

    if (numb1 > numb2) {
        result = numb1;
    } else {
        result = numb2;
    }

    return result;
}

@end

int main () {
    /* the local variable definition */
    int x = 200;
    int y = 100;
    int ret;

    SampleClass *sampleClass = [[SampleClass alloc] init];

    /* calling method to get the max value */
    ret = [sampleClass max:x andNum2:y];
    NSLog(@"Max value is: %d\n", ret );
    return 0;
}
```

## FUNCTION ARGUMENTS

If a function accepts arguments, it must define variables that accept the arguments' values in Objective-C. In Objective-C, these variables are known as the function's formal parameters.

The formal parameters operate similarly to other local variables within the function, generated upon entrance and removed upon departure.

There are two methods for passing arguments to a function when calling it.

| Sr. No. | Call Type and Description |
| :--- | :--- |
| 1 | Call by value<br>This method replicates the real value of an argument into the function's formal parameter. Changes to the parameter within the function do not affect the argument in this case. |
| 2 | Call by reference<br>This method inserts an argument's address into the formal parameter. The address is utilized within the function to obtain the actual parameter used in the call. This signifies that changes to the parameter affect the argument. |

To pass arguments, Objective-C employs call by value by default. In general, this implies that code within a function cannot change the arguments used to call the function, and the preceding example is utilized the same way when using the max() function.

## BLOCKS IN OBJECTIVE-C

An Objective-C class is a type of object that combines data with associated functionality. It is sometimes more appropriate to express a single job or unit of action rather than the collection of methods.

The addition of blocks to C, Objective-C, and C++ has made it possible to create separate chunks of code that can be handed to methods and functions like values. Add blocks to collections like NSArray or NSDictionary as they are Objective-C objects. They are comparable to closures or lambdas in other programming languages since they may also catch values from the surrounding scope.
