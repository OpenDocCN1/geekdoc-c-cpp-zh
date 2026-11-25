
your learning right. It is very tempting to dash ahead, focusing on the parts of programming that – like what is described in the rest of this chapter – are concrete and immediately useful and to ignore the “softer,” more conceptual parts of the art of software development. However, good programmers and system designers know (often having learned the hard way) that concerns about structure lie at the heart of good software and that ignoring structure leads to expensive messes. Without structure, you are (metaphorically speaking) building with mud bricks. It can be done, but you’ll never get to the fifth floor (mud bricks lack the structural strength for that). If you have the ambition to build something reasonably permanent, you pay attention to matters of code structure and organization along the way, rather than having to come back and learn them after failures.

## 4.3 Expressions

The most basic building block of programs is an expression. An expression computes a value from a number of operands. The simplest expression is simply a literal value, such as 10, ‘a’, 3.14, or “Norah”.

Names of variables are also expressions. A variable represents the object of which it is the name. Consider:

```
```
// compute area:
int length = 20;    // a literal integer (used to initialize a variable)
int width = 40;
int area = length*width;  // a multiplication
```
```

Here the literals 20 and 40 are used to initialize the variables length and width. Then, length and width are multiplied; that is, we multiply the values found in length and width. Here, length is simply shorthand for “the value found in the object named length.” Consider also

```
length = 99; // assign 99 to length
```

Here, as the left-hand operand of the assignment, length means “the object named length,” so that the assignment expression is read “Put 99 into the object named by length.” We distinguish between length used on the left-hand side of an assignment or an initialization (“the lvalue of length” or “the object named by length”) and length used on the right-hand side of an assignment or initialization (“the rvalue of length,” “the value of the object named by length,” or just “the value of length”). In this context, we find it useful to visualize a variable as a box labeled by its name:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_127_0.png)

That is, length is the name of an object of type int containing the value 99. Sometimes (as an lvalue) length refers to the box (object) and sometimes (as an rvalue) length refers to the value in box.

We can make more complicated expressions by combining expressions using operators, such as + and *, in just the way that we are used to. When needed, we can use parentheses to group expressions:

```
int perimeter = (length+width)*2; // add then multiply
```

Without parentheses, we’d have had to say

```
int perimeter = length*2+width*2;
```

which is clumsy, and we might even have made this mistake:

```
int perimeter = length+width*2; // add width*2 to length
```

This last error is logical and cannot be found by the compiler. All the compiler sees is a variable called perimeter initialized by a valid expression. If the result of that expression is nonsense, that’s your problem. You know the mathematical definition of a perimeter, but the compiler doesn’t.

The usual mathematical rules of operator precedence apply, so length+width*2 means length+(width*2). Similarly a*b/c/d means (a*b)/(c/d) and not a*(b+c)/d. See §A.5 for a precedence table.

The first rule for the use of parentheses is simply “If in doubt, parenthesize,” but please do learn enough about expressions so that you are not in doubt about a*b+c/d. Overuse of parentheses, as in (a*b)+(c/d), decreases readability.

Why should you care about readability? Because you and possibly others will read your code, and ugly code slows down reading and comprehension. Ugly code is not just hard to read, it is also much harder to get correct. Ugly code often hides logical errors. It is slower to read and makes it harder to convince yourself – and others – that the ugly code is correct. Don’t write absurdly complicated expressions such as

```
a*b+c/d*(e-fg)/h+7 // too complicated
```

and always try to choose meaningful names.

### 4.3.1 Constant expressions

Programs typically use a lot of constants. For example, a geometry program might use π and an inch-to-centimeter conversion program will use a conversion factor such as 2.54. Obviously, we want to use meaningful names for those constants (as we did for pi; we didn’t say 3.14159). Similarly, we don’t want to change those constants accidentally. Consequently, C++ offers the notion of a symbolic constant, that is, a named object to which you can’t give a new value after it has been initialized. For example:

```cpp
constexpr double pi = 3.14159;
pi = 7;              // error: assignment to constant
double c = 2 * pi * r; // OK: we just read pi; we don’t try to change it
```

Such constants are useful for keeping code readable. You might have recognized 3.14159 as an approximation to pi if you saw it in some code, but would you have recognized 299792458? Also, if someone asked you to change some code to use pi with the precision of 12 digits for your computation, you could search for 3.14 in your code, but if someone incautiously had used 227, you probably wouldn’t find it. It would be much better just to change the definition of pi to use the more appropriate value:

```cpp
constexpr double pi = 3.14159265359;
```

Consequently, we prefer not to use literals (except very obvious ones, such as 0 and 1) in most places in our code. Instead, we use constants with descriptive names. Non-obvious literals in code (outside definitions of symbolic constants) are derisively referred to as *magic constants*.

In some places, such as case labels (§4.4.1.3), C++ requires a *constant expression*, that is, an expression with an integer value composed exclusively of constants. For example:

```cpp
constexpr int max = 17;   // if a literal is a constant expression
int val = 19;

max+2                   // if a constant expression (a const int plus a literal)
val+2                   // not a constant expression: it uses a variable
```

And by the way, 299792458 is one of the fundamental constants of the universe: the speed of light in vacuum measured in meters per second. If you didn’t instantly recognize that, why would you expect not to be confused and slowed down by other literals embedded in code? Avoid magic constants!

A constexpr symbolic constant must be given a value that is known at compile time. For example:

```cpp
constexpr int max = 100;

void use(int n)
{
    constexpr int c1 = max+7;    // OK: c1 is 107
    constexpr int c2 = n+7;      // error: we don't know the value of c2
    // ...
}
```

To handle cases where the value of a “variable” that is initialized with a value that is not known at compile time but never changes after initialization, C++ offers a second form of constant (a const):

```cpp
constexpr int max = 100;

void use(int n)
{
    constexpr int c1 = max+7;    // OK: c1 is 107
    const int c2 = n+7;          // OK, but don't try to change the value of c2
    // ...
    c2 = 7;                      // error: c2 is a const
}
```

Such “const variables” are very common for two reasons:

- C++98 did not have constexpr, so people used const.
- “Variables” that are not constant expressions (their value is not known at compile time) but do not change values after initialization are in themselves widely useful.

### 4.3.2 Operators

We just used the simplest operators. However, you will soon need more as you want to express more complex operations. Most operators are conventional, so we’ll just explain them later as needed and you can look up details if and when you find a need. Here is a list of the most common operators:

| Name | Comment |
| :--- | :--- |
| f(a) function call | pass a to f as an argument |
| ++val pre-increment | increment and use the incremented value |
| --val pre-decrement | decrement and use the decremented value |
| !a not | result is bool |
| -a unary minus | |
| a*b multiply | |
| a/b divide | |
