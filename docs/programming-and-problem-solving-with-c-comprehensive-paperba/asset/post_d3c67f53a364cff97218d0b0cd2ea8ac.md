
A rule of thumb is to avoid reference parameters in the parameter list of a value-returning module, and to use value parameters exclusively. Let's look at a function that demonstrates the importance of this rule. Suppose we define the following function:

```
int SideEffect(int& n)
{
    int result = n * n;
    n++;    // Side effect
    return result;
}
```

This function returns the square of its incoming value, but it also increments the caller's argument before returning. Now suppose we call this function with the following statement:

```
y = x + SideEffect(x);
```

If x is originally 2, what value is stored into y? The answer depends on the order in which your compiler generates code to evaluate the expression. If the compiled code calls the function first, then the answer is 7. If it accesses x first in preparation for adding it to the function result, then the answer is 6. This uncertainty is precisely why you should not use reference parameters with value-returning functions. A function that causes an unpredictable result has no place in a well-written program.

An exception to this rule is when a module is being designed for C++ implementation using an I/O stream object as a parameter. Recall that C++ requires stream objects to be passed as reference parameters. Keep in mind that reading from or writing to a file within a function is really a side effect. If you choose to go this route, be sure that your decision is clearly documented in the postcondition.

There is another advantage to using only value parameters in a value-returning function definition. You can use constants and expressions as arguments. For example, we can call the IsTriangle function using literals and other expressions:

```
if (IsTriangle(30.0, 60.0, 30.0 + 60.0))
    cout << "The three angles form a valid triangle.";
else
    cout << "The 3 angles do not form a triangle.";
```

## When to Use Value-Returning Functions

There aren't any formal rules that specify when to use a void function and when to use a value-returning function, but here are some guidelines:

- 1. If the module must return more than one value or modify any of the caller's arguments, do not use a value-returning function.
- 2. Avoid using value-returning functions to perform I/O. If you must, clearly document the side effect in the postcondition.
- 3. If only one value is returned from the module and it is a Boolean value, a value-returning function is appropriate.
- 4. If only one value is returned and it is to be used immediately in an expression, a value-returning function is appropriate.
- 5. When in doubt, use a void function. You can recode any value-returning function as a void function by adding an extra outgoing parameter to carry back the computed result.
- 6. If both a void function and a value-returning function are acceptable, use the form you feel more comfortable implementing.

Value-returning functions were included in C++ to provide a way of simulating the mathematical concept of a function. The C++ standard library supplies a set of commonly used mathematical functions through the header file `cmath`. A list of these appears in Appendix C.

- 9.4.1 If a module has three In parameters and one Out parameter, should it be implemented as a void function or a value-returning function? (p. 432)
- 9.4.2 What distinguishes a value-returning function from a void function? (pp. 422–424)
- 9.4.3 Given the following function heading, how would you write a call to it that will pass it the value 98.6 and assign the result to the variable `fever`? (pp. 422–424)
- `bool TempCheck(float temp)`
- 9.4.4 How many values are returned from a value-returning function? (p. 422)
- 9.4.5 What is a function value type? (p. 422)
- 9.4.6 What are the two forms of the Return statement? (p. 423)

## 9.5 Type Coercion in Assignments, Argument Passing, and Return of a Function Value

In general, promotion of a value from one type to another does not cause loss of information. Think of promotion as the process of moving your baseball cards from a small shoe box to a larger shoe box. All of the cards still fit into the new box and there is room to spare. By comparison, demotion (or narrowing) of data values can potentially cause loss of information. Demotion is like moving a shoe box full of baseball cards into a smaller box—something has to be thrown out.

> Demotion (narrowing): The conversion of a value from a “higher” type to a “lower” type according to a programming language’s precedence of data types. Demotion may cause loss of information.

Considering the assignment operation

```
v = e
```

where `v` is a variable and `e` is an expression. Regarding the data types of `v` and `e`, there are three possibilities:

- 1. If the types of `v` and `e` are the same, no type coercion is necessary.
- 2. If the type of `v` is “higher” than that of `e`, then the value of `e` is promoted to `v`’s type before being stored into `v`.
- 3. If the type of `v` is “lower” than that of `e`, the value of `e` is demoted to `v`’s type before being stored into `v`.

Demotion, which you can think of as shrinking a value, may cause loss of information:

- Demotion from a longer integral type to a shorter integral type (such as from `long` to `int`) results in discarding the leftmost (most significant) bits in the binary number representation. The result may be a drastically different number.
- Demotion from a floating-point type to an integral type causes truncation of the fractional part (and an undefined result if the whole-number part will not fit into the destination variable). The result of truncating a negative number varies from one machine to another.

Demotion from a longer floating-point type to a shorter floating-point type (such as from double to float) may result in a loss of digits of precision.

Our description of type coercion in an assignment operation also holds for argument passing (the mapping of arguments onto parameters) and for returning a function value with a Return statement. For example, assume that INT_MAX on your machine is 32767 and that you have the following function:

```
void DoSomething( int n )
{
 :
}
```

If the function is called with the statement

```
DoSomething(50000);
```

then the value 50000 (which is implicitly of type long because it is larger than INT_MAX) is demoted to a completely different, smaller value that fits into an int location. In a similar fashion, execution of the function

```
int SomeFunc( float x )
{
 :
 return 70000;
}
```

causes demotion of the value 70000 to a smaller int value because int is the declared type of the function return value.

One interesting consequence of implicit type coercion is the futility of declaring a variable to be unsigned, in hopes that the compiler will prevent you from making a mistake like this:

```
unsignedVar = -5;
```

The compiler does not complain at all. It generates code to coerce the int value to an unsigned int value. But if you now print out the value of unsignedVar, you'll see a strange-looking positive integer. As we have pointed out before, unsigned types are most appropriate for advanced techniques that manipulate individual bits within memory cells. It's best to avoid using unsigned for ordinary numeric computations.

To be safe, avoid implicit coercion whenever you can!

## BACKGROUND INFORMATION

### Ignoring a Function Value

A peculiarity of the C++ language is that it lets you ignore the value returned by a value-returning function. For example, you could write the following statement in your program without any complaint from the compiler:

```
sqrt( x );
```

![](img/072322c3be4443731901ac3fb2a79d1a_461_0.png)

When this statement is executed, the value returned by sqrt is promptly discarded. This function call has absolutely no effect except to waste the computer's time by calculating a value that is never used.

Clearly, this call to sqrt is a mistake. No programmer would write that statement intentionally. But C++ programmers occasionally write value-returning functions in a way that allows the caller to ignore the function value.

Consider this example from the C++ standard library. The library provides a function named remove, the purpose of which is to delete a file from the system. It takes a single argument—a C string specifying the name of the file—and returns a function value. This function value is an integer notifying you of the status: 0 if the operation succeeded, and nonzero if it failed. Here is how you might call the remove function:

```
status = remove("junkfile.dat");
if (status != 0)
    PrintErrorMsg();
```

If you assume that the system always succeeds at deleting a file, you can ignore the returned status by calling remove as though it were a void function:

```
remove("junkfile.dat");
```

The remove function is sort of a hybrid between a void function and a value-returning function. Conceptually, it is a void function; its principal purpose is to delete a file, not to compute a value to be returned. Literally, though, it's a value-returning function. It does return a function value—the status of the operation (which you can choose to ignore).

In this book, we don't write hybrid functions. We prefer to keep the concept of a void function distinct from a value-returning function. Nevertheless, there are two reasons why every C++ programmer should know about the possibility of ignoring a function value. First, if you accidentally call a value-returning function as if it were a void function, the compiler won't prevent you from making the mistake. Second, you sometimes encounter this style of coding in other people's programs and in the C++ standard library. Several of the library functions are technically value-returning functions, but the function value is used simply to return something of secondary importance, such as a status value.

- 9.5.1 What can occur with the demotion of a data value? (p. 433)
- 9.5.2 What happens when we assign a long value to an int value? (p. 433)
- 9.5.3 Give an example of automatic coercion that may be dangerous and lead to unexpected results. (p. 434)
- 9.5.4 What parts of a function are affected by type coercion? (p. 433)
