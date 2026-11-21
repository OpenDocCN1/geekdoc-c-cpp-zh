# # Functions That Return a Boolean Value

A function may return a `bool` value. Such a function can be used in a Boolean expression to control an `if-else` statement or to control a loop statement, or it can be used anywhere that a Boolean expression is allowed. The returned type for such a function should be the type `bool`.

A call to a function that returns a Boolean value of `true` or `false` can be used anywhere that a Boolean expression is allowed. This can often make a program easier to read. By means of a function declaration, you can associate a complex Boolean expression with a meaningful name and use the name as a Boolean expression in an `if-else` statement or anywhere else that a Boolean expression is allowed. For example, the statement

```
```cpp
if (((rate >= 10) && (rate < 20)) || (rate == 0))
    ...
```
```

can be made to read

```
```cpp
if (appropriate(rate))
    ...
```
```

provided that the following function has been defined:

```
```cpp
bool appropriate(int rate)
    return (((rate >= 10) && (rate < 20)) || (rate == 0));
}```
```

# # Alternate Form for Function Declarations

You are not required to list formal parameter names in a function declaration. The following two function declarations are equivalent:

```
```cpp
double total_cost(int number_par, double price_par);
```
```

and

```
```cpp
double total_cost(int, double);
```
```

We will always use the first form so that we can refer to the formal parameters in the comment that accompanies the function declaration. However, you will often see the second form in manuals that describe functions.²

²All C++ needs to link to your program to the library for your function is the function name and sequence of types of the formal parameters. The formal parameter names are important only to the function definition. However, programs should communicate to programmers as well as to compilers. It is frequently very helpful in understanding a function to use the name that the programmer attaches to the function's data.