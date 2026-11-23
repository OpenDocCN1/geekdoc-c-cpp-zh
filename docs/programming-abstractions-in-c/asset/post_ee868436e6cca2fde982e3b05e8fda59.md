
## Chapter 2 Functions and Libraries

> I have always imagined Paradise as a kind of library.
> — Jorge Luis Borges, “Poem of the Gifts,” 1960

As you know from the examples from Chapter 1, programs in C++ typically consist of a sequence of functions. This chapter looks more expansively at the idea of a function and the realization of that concept in C++. In addition, this chapter explores how functions can be stored in libraries, which makes it easier to use those functions in a variety of applications.

### 2.1 The idea of a function

When you are in the early stages of your study of programming, your most important responsibility is learning how to use functions effectively in programs. Fortunately, the concept of a function is likely to be familiar from mathematics, so that you're not learning a new concept completely from scratch. At the same time, functions in C++ are much more general than their counterparts in mathematics, which means that you'll have to move beyond the mathematical conception and think more expansively about how you might use functions as a programmer. The sections that follow begin with the mathematical notion of a function and then generalize that concept to encompass the applications of functions in the programming domain.

### Functions in mathematics

When you studied mathematics in high school, you almost certainly encountered the concept of a function. For example, you might have seen a function definition like

$f(x) = x^2 + 1$

which states that the function f transforms a number x into the square of x plus one. For any value of x, you can compute the value of the function simply by evaluating the formula that appears in the definition. Thus, the value of f(3) is 3^2 + 1, or 10.

Ever since the development of FORTRAN in the 1950s, programming languages have incorporated this mathematical approach to functions into their computational framework. For example, building on the examples of functions you saw in Chapter 1, you know that you can implement the function f in C++ like this:

```
double f(double x) {
    return x * x + 1;
}
```

This definition includes various bits of syntax that are absent from the mathematical formulation, but the basic idea is the same. The function f takes an input value represented by the variable x and returns as its output the value of the expression x * x + 1.

### Functions in programming

In programming languages, the concept of a function is more general than it is in mathematics. Like their mathematical counterparts, functions in C++ can specify input values, but don't need to do so. Similarly, functions in C++ aren't required to return results. The essential characteristic of a C++ function is that it associates a computational operation—specified by a block of code that forms the *body* of the function—with a particular name. Once a function has been defined, other parts of the program can trigger the associated operations using only the function name. There is no need to repeat the code for the underlying operation, because the steps required to implement that operation are specified in the function body.

This model of functions in the context of programming makes it possible to define several terms that are essential to understanding how functions work in C++. First of all, a *function* is a block of code that has been organized into a separate unit and given a name. The act of using the name to invoke that code is known as *calling* that function. To specify a function call in C++, you write the name of the function, followed by a list of expressions enclosed in parentheses. These expressions, called *arguments*, allow the calling program to pass information to the function. If a function requires no information from its caller, it need not have any arguments, but an empty set of parentheses must appear in both the function definition and any calls to that function.

Once called, the function takes the data supplied as arguments, does its work, and then returns to the program at the point in the code from which the call was made. Remembering what the calling program was doing so that the program can get back to the precise location of the call is one of the essential characteristics of the function-calling mechanism. The operation of going back to the calling program is called *returning* from the function. As it returns, a function often passes a value back to its *caller*. This operation is called *returning a value*.

### The advantages of using functions

Functions play several important roles in a programming language. First, defining functions makes it possible to write the code for an operation once but then use it many times. The ability to invoke the same sequence of instructions from many parts of a program can dramatically reduce its size. Having the code for a function appear in just one place also makes a program easier to maintain. If you need to make a change in the way a function operates, it is far easier to do so if the code appears only once than if the same operations are repeated throughout the code.

Defining a function, however, is valuable even if you use that function only once in a particular program. The most important role that functions play is that they make it possible to divide a large program into smaller, more manageable pieces. This process is called **decomposition**. As you almost certainly know from your prior experience with programming, writing a program as one monolithic block of code is a sure-fire recipe for disaster. What you want to do instead is subdivide the high-level problem into a set of lower-level functions, each of which makes sense on its own. Finding the right decomposition, however, turns out to be a challenging task that requires considerable practice. If you choose the individual pieces well, each one will have integrity as a unit and make the program as a whole much simpler to understand. If you choose unwisely, the decomposition can easily get in your way. There are no hard-and-fast rules for selecting a particular decomposition. Programming is an art, and you will learn to choose good decomposition strategies mostly through experience.

As a general rule, however, it makes sense to begin the decomposition process starting with the main program. At this level, you think about the problem as a whole and try to identify the major pieces of the entire task. Once you figure out what the big pieces of the program are, you can define them as independent functions. Since some of these functions may themselves be complicated, it is often appropriate to decompose them into still smaller ones. You can continue this process until every piece of the problem is simple enough to be solved on its own. This process is called **top-down design** or **stepwise refinement**.

### Functions and algorithms

In addition to their role as a tool for managing complexity, functions are important in programming because they provide a basis for the implementation of **algorithms**, which are precisely specified strategies for solving computational problems. The term comes from the name of the ninth-century Persian mathematician Abu Ja'far Mohammed ibn Mūsā al-Khwārizmi, whose treatise on mathematics entitled *Kitab al jabr w'al-muqabala* gave rise to the English word *algebra*. Mathematical algorithms, however, go back much further in history, and certainly extend at least as far as the early Greek, Chinese, and Indian civilizations.

One of the earliest known algorithms worthy of that distinction is named for the Greek mathematician Euclid, who lived in Alexandria during the reign of Ptolemy I (323–283 BCE). In his great mathematical treatise called *Elements*, Euclid outlines a procedure for finding the **greatest common divisor** (or **gcd** for short) of two integers x and y, which is defined to be the largest number that divides evenly into both. For example, the gcd of 49 and 35 is 7, the gcd of 6 and 18 is 6, and the gcd of 32 and 33 is 1. In modern English, Euclid's algorithm can be described as follows:

- 1. Divide x by y and compute the remainder; call that remainder r.
- 2. If r is zero, the algorithm is complete, and the answer is y.
- 3. If r is not zero, set x to the old value of y, set y equal to r, and repeat the process.
