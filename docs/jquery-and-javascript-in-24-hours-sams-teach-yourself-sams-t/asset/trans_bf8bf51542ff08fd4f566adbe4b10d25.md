

The expression can return a value by specifying its return type (or auto) after a -> operator.

Here's a rewrite of the previous example that returns the sum of multiplying x and y.

```
auto multiply = [](int x, int y) -> int { return x * y; };
int sum = multiply(7, 17);
std::cout << "Total: " << sum << std::endl;
```

A lambda expression normally does not have access to the variables defined in the scope that encloses the expression.

You can change this with the last part of the expression to be put to work: the [] square brackets, which are called the capture block.

To make one or more variables from the enclosing scope available in the lambda expression, list them inside the [] brackets separated by commas.

This code puts the capture block to use:

```
int x = 7;
auto multiply = [x](int y) -> int { return x * y; };
int sum = multiply(17);
std::cout << "Total: " << sum << std::endl;
```

The output remains the same.

## Summary

Many programmers have begun to use the term Modern C++ to refer to C++14 and its predecessor C++11. With new versions coming out at a much speedier pace than in the past, C++ creator Bjarne Stroustrup has expressed enormous excitement about the current state of the language. He wrote on his website, “The pieces just fit together better than they used to and I find a higher-level style of programming more natural than before and as efficient as ever.”

For more of his thoughts, visit his site at www.stroustrup.com.

## Q&A

- Q. Are there any risks to using the auto keyword?
- A. One of the biggest is when you’re mistaken about what data type is being assigned by the statement. A common blunder in C++ is to assume that the literal 3.5 is a float literal. It’s actually a double. So if you’ve created an auto-typed variable using a value like that and you don’t realize it’s a double, you could make assumptions about how you can use the variable in a program.

- Q. With C++11 and C++14 coming just three years apart, when is the next version of C++ expected to come out?
- A. The current plan is to produce the next version during the year 2017 as C++17, keeping the streak of three-year intervals that is dramatically faster than how the language used to be improved.

The version has not yet been declared “feature complete” at the time of this writing, so it’s not yet clear this schedule will be hit.

The working name C++1z has been adopted during development as an indicator it may slide to 2018 or 2019 if there are unexpected delays or obstacles to implementation.

For the current status of this version, visit the C++ standardization website at https://isocpp.org/std/status.

- Q. Who invented the crossword puzzle?
- A. The crossword puzzle was devised by Arthur Wynne in 1913 for the New York World newspaper. The first one was published on December 21, 1913, and described as a “Word-Cross.”

Wynne created new puzzles each week for the newspaper. His puzzles had the same rules as current crossword puzzles but an unusual shape. Words crisscrossed each other on a diamond shaped grid with black squares in the middle.

Wynne quickly settled on a rectangular shape and the name “Cross-Word.” Eleven years later in 1924, fledgling book publishers Dick Simon and Lincoln Schuster introduced crosswords to an international audience by issuing a collection of New York World puzzles that became a bestseller.

The first crossword puzzle is available online at www.fun-with-words.com/worlds_first_crossword.html. If you can figure out a seven-letter word for “a written acknowledgment” that starts with R, I’d appreciate the help.

## Workshop

Now that you’ve spent an hour on the future of C++, answer a few questions and undertake exercises to see how much knowledge you brought back to the present.

## Quiz

- 1. Which of the following is not an acceptable place to use the auto keyword?
- A. Initializing a variable with a literal
- B. Returning a value from a function
- C. Both A. and B. are acceptable

- 2. What types can a `nullptr` be converted to using casting?
- A. int
- B. bool
- C. none

- 3. What can the `constexpr` keyword be used to define?
- A. Functions
- B. Variables
- C. Functions and variables

## Answers

- 1. C. The `auto` keyword can be used as the type of a variable when it is initialized and the type of a function parameter.
- 2. B. The `nullptr` has the `bool` value of `false` after being cast, which C++ supports because of existing code that relies on the behavior.
- 3. C. Any variable or function declared with `constexpr` is implicitly treated as a `const`.

## Activities

- 1. Write a program that takes the U.S. national debt, adds $2.35 billion a day for 10 days and displays the result with a lambda expression.
- 2. Write a program with a `square()` function that multiplies a number by itself and has two auto-typed variables as parameters. Call the function multiple times with an `int`, `long`, `float`, and `double`. Store the result of the function in an auto-typed variable and display it.

To see solutions to these activities, visit this book’s website at http://cplusplus.cadenhead.org.

This page intentionally left blank

## HOUR 22
## Employing Object-Oriented Analysis and Design

### What You'll Learn in This Hour:

- How to analyze problems from an object-oriented perspective
- How to design your program from an object-oriented perspective
- How to apply the syntax of C++ to implement design objectives
- How to design for reusability and extensibility

### The Development Cycle

Many books and articles have been written about the development cycle. Some propose a waterfall technique, in which designers determine what the program should do. Architects determine how the program will be built, what classes will be used, and so forth. Programmers implement the design and architecture. By the time the design and architecture are given to the programmer, they are complete; all the programmer needs to do is implement the required functionality.

Even if the waterfall technique worked, it would be a poor technique for writing good programs. As the programmer proceeds, there is a necessary and natural feedback cycle between what has been written so far and what remains to be done. While it is true that good C++ programs are designed in great detail before a line of code is written, it is not true that that design remains unchanged throughout the cycle.

The amount of design that must be finished up front, before programming begins, is a function of the size of the program. A highly complex effort, involving dozens of programmers working for many months, will require a more fully articulated architecture than a quick-and-dirty application written in one day by a single programmer.

This hour focuses on the design of large, complex programs that will be expanded and enhanced over many years. Many programmers enjoy working at the bleeding edge of technology; they tend to write programs whose complexity pushes at the limits of their tools and understanding. In many ways, C++ was designed to extend the complexity that a programmer can manage.

### Simulating an Alarm System

A simulation is a computer model of a real-world system. There are many reasons to build a simulation, but a good design must start with an understanding of what questions you hope the simulation will answer.

As a starting point, examine this problem: You have been asked to simulate the alarm system for a house. The house has four bedrooms, a finished basement, and an under-the-house garage.

The downstairs has the following windows: three in the kitchen, four in the dining room, one in the half-bathroom, two each in the living room and the family room, and two small windows next to the front door. All four bedrooms are upstairs, each bedroom has two windows except for the master bedroom, which has four. There are two baths, each with one window. Finally, there are four half-windows in the basement and one window in the garage.

Normal access to the house is through the front door. In addition, the kitchen has a sliding glass door, and the garage has two doors for the cars and one door for easy access to the basement. There also is a cellar door in the backyard.

All the windows and doors have alarms, and there is a panic button on each phone and one next to the bed in the master bedroom. The grounds have alarms, as well, although these alarms are carefully calibrated so that they are not set off by small animals or birds.

A central alarm system in the basement sounds a warning chirp when the alarm has been tripped. If the alarm is not disabled within a set amount of time, the police are called. If a panic button is pushed, the police are called immediately.

The alarm also is wired into the fire and smoke detectors and the sprinkler system. The alarm system itself is fault tolerant, has its own internal backup power supply, and is encased in a fireproof box.

### Conceptualization

In the conceptualization phase, you try to understand what the customer hopes to gain from the program: What is this program for? What questions might this simulation answer? For example, you might be able to use the simulation to answer these questions: How long might a sensor be broken before anyone notices? Is there a way to defeat the window alarms without the police being notified?

The conceptualization phase is a good time to think about what is inside the program and what is outside. Are the police represented in the simulation? Is control of the actual house alarm in the system itself?

