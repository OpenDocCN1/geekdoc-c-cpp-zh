
For this expression to be true, x must be greater than 5 and either y or z must be greater than 5.

> It is often a good idea to use extra parentheses in a complex logical expression just to clarify what the statement is doing. The left-to-right precedence of logical operators is easy for the compiler to understand, but not always clear to programmers. The goal is to write programs that work and that are easy to understand.

## Tricky Expression Values

Expressions produce the values true or false. In C++, the value 0 also is considered false and any other value is true. Some C++ programmers take advantage of this feature in if statements:

```
if (zombies)
    std::cout << "There are " << x << " zombies left\n";
```

When zombies equals 0, the if expression is false and the zombie count is not displayed. When zombies equals any other number, the expression is true and the count is shown. This code is the same as the following:

```
if (zombies == 0)
    std::cout << "There are " << x << " zombies left\n";
```

Both statements are legal, but the latter is clearer. It is good programming practice to reserve the former method for true tests of logic, rather than for testing for nonzero values.

These two statements also are equivalent:

```
if (x)
if (x == 0)
```

Both statements are true when x equals 0. The second statement is somewhat easier to comprehend.

## Summary

During this hour, you learned about statements, expressions, and operators, the basic building blocks of a C++ program.

Statements are individual lines of code that perform specific tasks. A program consists of hundreds, thousands, or even millions of statements. Each statement ends with a semicolon.

Expressions are statements or portions of statements that produce a value. The value can be assigned to a variable using the assignment operator =.

Operators are symbols that cause the compiler to take action. Operators can assign values, perform mathematical operations such as addition or division, compare two values, and handle logical comparisons.

The conditional statements if and else can cause statements to be executed only if a specific condition is true. These conditions often are defined as expressions.

## Q&A

Q. Because precedence determines which operators are acted on first, why use parentheses when you don’t need them?

A. Precedence isn’t always as clear to a programmer looking at code as it is to the C++ compiler. Using parentheses to make a program more understandable to the people working on it will pay off in the long run.

Q. What effect do tabs, spaces, and newline characters have on a program?

A. These characters, which are called whitespace, are ignored by the compiler and have no effect on the program. Their purpose is to make programs easier for humans to understand. Poor indentation can make it difficult to determine which statement belongs to an if conditional, where a compound statement begins and ends, and so on.

Q. Are negative numbers true or false?

A. Every number except for 0, whether positive and negative, is treated as true.

Q. Who gets to decide what a newly discovered animal is named?

A. The naming system for new species is guided by the International Code of Zoological Nomenclature, a set of rules that determine how the name is structured.

The person who discovers the animal usually gets to select its name, which is submitted for approval to the International Commission of Zoological Nomenclature at the National History Museum in London, England.

If you have discovered a new species, visit the commission’s web site at www.iczn.org.

Most discoverers base the name on themselves, but some have started selling the rights to raise money towards conservation efforts. In 2005, the online casino GoldenPalace.Com paid $650,000 to name a new primate Callicebus aureipalati. Aureipalati means “golden palace” in Latin.

The German non-profit group Biopat sells naming rights to new species for a €2,600 Euro donation (currently around $3,450 U.S.). Visit the group’s website at www.biopat.de/englisch for details.

## Workshop

Now that you’ve learned about expressions and statements, it is time for you to answer a few questions and do a couple of exercises to firm up your knowledge about these topics.

## Quiz

- 1. What is the difference between x++ and ++x?
  - A. There is no difference.
  - B. The second form is not permitted in C++.
  - C. They increment the value of x at different times.

- 2. What is the difference between an l-value and an r-value?
  - A. Only r-values can be used in expressions.
  - B. Some r-values cannot be l-values, but all l-values can be r-values.
  - C. Both a and b.

- 3. What does the modulo operator do?
  - A. It performs integer division.
  - B. It produces the remainder of an integer division.
  - C. It produces the square root of a number.

## Answers

- 1. C. The first uses the postfix operator and the second uses the prefix operator.
  Postfix evaluates x before incrementing it, while prefix increments x before it is evaluated. The choice of postfix or prefix affects the value of x when it is used in an expression.

- 2. B. An l-value appears on the left side of an = assignment operator, while an r-value appears on the right. All l-values also can appear on the right side of the operator, but some r-values (such as literals) cannot act as l-values.

- 3. B. It calculates the remainder after performing integer division on the supplied operands.

## Activities

- 1. Create a version of the NewGrader program that does not include the return statements, except for the final one. Run it with numerous test values until you spot the bug, and then figure out why it's happening.

- 2. Write a program that asks for a user's grade from 1 to 100, asks what the passing-grade is on the same scale, and reports whether the user passed.

To see solutions to these activities, visit this book's website at http://cplusplus.cadenhead.org.

## HOUR 5

### Calling Functions

### What You'll Learn in This Hour:

- What a function does
- How to declare and define functions
- How to call functions with arguments
- How to return a value from a function

### What Is a Function?

A function is a section of a program that can act on data and return a value. Every C++ program has at least one function, the main() function called automatically when the program runs. This function can contain statements that call other functions, some of which might call others, and so on.

Each function has a name that's used to call the function. The execution of the program branches to the first statement in that function and continues until it reaches a return statement or the last statement of the function. At that point, execution resumes at the place where the function was called.

A well-designed function performs a specific task. Complicated tasks should be broken down into multiple functions, which each can be called in turn. This makes your code easier to understand and maintain.

### Declaring and Defining Functions

Before you can write the code for a function, you must declare it.

A function declaration tells the compiler the function's name, the type of data the function produces, and the types of any parameters received by the function. A function's declaration, which also is called its prototype, contains no code.

The declaration tells the compiler how the function works. The function prototype is a single statement, which ends with a semicolon.

The argument list is a list of each parameter and its type, separated by commas.

Here's a declaration for a function that determines a rectangle's area using length and width parameters:

```
int findArea(int length, int width);
```

The three parts of the declaration are the following:

- The return type, int
- The name, findArea
- The type and name of two parameters, an int named length and an int named width

The function prototype must match the three elements of the function or the program won't compile. The only thing that doesn't need to match is the name of the parameters. A function declaration doesn't need to name parameters at all. The previous declaration could be rewritten as follows:

```
int findArea(int, int);
```

Although this is permitted, it makes the function prototype less clear than if parameters names had been used.

The function's name is a short identifier that describes the task it performs. Because the name cannot contain spaces, a common convention is to capitalize each word in the name except for the first. That's why the A is capitalized in the name findArea.

All functions are structured the same as a program's main() function. The statements in the function are enclosed within an opening { brace and a closing } brace. If the function returns a value, there should be at least one return statement that returns a literal or variable of the proper return type.
