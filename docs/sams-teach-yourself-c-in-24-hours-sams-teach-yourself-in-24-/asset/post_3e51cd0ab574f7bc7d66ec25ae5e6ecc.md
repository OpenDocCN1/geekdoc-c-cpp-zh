
```
15:     std::cin >> strength;
16:
17:     std::cout << "\nEnter accuracy (1-50): ";
18:     std::cin >> accuracy;
19:
20:     std::cout << "\nEnter dexterity (1-50): ";
21:     std::cin >> dexterity;
22:
23:     // calculate character combat stats
24:     auto attack = strength * (accuracy / maximum);
25:     auto damage = strength * (dexterity / maximum);
26:
27:     std::cout << "\nAttack rating: " << attack << "\n";
28:     std::cout << "Damage rating: " << damage << "\n";
29: }
```

This program displays output such as the following:

Enter strength (1-100): 80
Enter accuracy (1-50): 45.5
Enter dexterity (1-50): 24

Attack rating: 72.8
Damage rating: 38.4

In lines 14–21, the user is asked to enter three attributes: the character’s strength, accuracy, and dexterity. In lines 24–25, these are plugged in to formulas to calculate an attack rating and damage rating. If this code were part of a game, the values would be used when the character engages in combat.

All six variables in the program make use of the auto keyword, so if users enter integers they are treated as int variables. If users enter floating-point values, they’re treated as double.

Run the program several times with different types of numeric input to see how the answers change in numeric format.

> There already was an auto keyword in C++ prior to version C++0x. It was supposed to be used to indicate that a variable was local in scope. The developers of C++ inspected millions of lines of code and found only a handful of uses, most of which were in test suites. They decided the keyword was redundant and useless and replaced it with this new functionality.
> 
> Any code that relies on the old meaning of auto will not work in C++0x.

## New for Loop

One disadvantage of C++ relative to languages such as Java is the amount of code required to do one of the most common tasks in programming. When you iterate through the elements of an array or another list, the code is verbose and inelegant.

C++0x adds a new for loop that's much easier for this task.

The for statement has two sections separated by a colon (:). The first is a reference that holds the value of the list or list element. The second is the name of the list.

```
int positions[5] = { 4, 3, 10, 25, 8 };
for (int &p: positions)
{
    p *= 3;
    std::cout << p << "\n";
}
```

This is called a range-based for loop and can be used on arrays, initializer lists, and any class that has a begin() and end() function that return iterators.

## Summary

The features introduced during this hour are just the first that have been implemented in compilers such as GCC (the GNU Compilers Collection).

C++0x will also include the following additions and improvements:

- The ability of constructors to call other constructors of that class
- A new return syntax for function templates
- Better virtual function overriding
- Unicode support for string literals
- User-defined literals
- The new built-in data type long long int

C++ creator Bjarne Stroustrup writes on his website that he's enormously excited about the new release: "C++0x feels like a new language: The pieces just fit together better than they used to and I find a higher-level style of programming more natural than before and as efficient as ever."

For more of his thoughts, visit his site at http://www2.research.att.com/~bs/C++0xFAQ.html.

## Q&A

Q. Are there any risks to using the auto keyword?

A. One of the biggest is when you're mistaken about what data type is being assigned by the statement. A common blunder in C++ is to assume that the literal 3.5 is a float literal. It's actually a double. So if you've created an auto-typed variable using a value like that and you don't realize it's a double, you could make assumptions about how you can use the variable in a program.

Q. When will C++0x be finished?

A. At the time of this writing, C++0x has been published as a final committee draft and is supposed to be out at the end of 2011. However, that estimate is coming from the same folks who once believed it would be done by 2008 or 2009. They're clearly following the standards of the old Paul Masson wine commercial, “We will sell no wine before its time.” The publication of the final committee draft meant that the C++ standards body was no longer considering new features, a big step toward the final release. But the group doing the work only meets three times a year for 6 days, so if a meeting does not reach agreement on issues, it pushes the process back another 4 months. Although it’s possible C++0x will be a Christmas present in 2011, a more likely estimate is that it will be here by mid-2012.

Q. Who invented the crossword puzzle?

A. The crossword puzzle was devised by Arthur Wynne in 1913 for the New York World newspaper. The first one was published on December 21, 1913, and described as a “Word-Cross.” Wynne created new puzzles each week for the newspaper. His puzzles had the same rules as current crossword puzzles but an unusual shape. Words criss-crossed each other on a diamond shaped grid with black squares in the middle. Wynne quickly settled on a rectangular shape and the name “Cross-Word.” Eleven years later in 1924, fledgling book publishers Dick Simon and Lincoln Schuster introduced crosswords to an international audience by issuing a collection of New York World puzzles that became a bestseller. The first crossword puzzle is available online at http://www.thinks.com/crosswords/first2.htm. If you can figure out a seven-letter word for “a written acknowledgment” that starts with R, I’d appreciate the help.

## Workshop

Now that you've spent an hour on the future of C++, answer a few questions and undertake exercises to see how much knowledge you brought back to the present.

### Quiz

- 1. Which of the following is not an acceptable place to use the auto keyword?
  - A. Initializing a variable with a literal
  - B. Initializing a variable with a function
  - C. Returning a value from a function

- 2. What types can a nullptr be converted to using casting?
  - A. int
  - B. bool
  - C. none

- 3. What can the constexpr keyword be used to define?
  - A. Functions
  - B. Variables
  - C. Functions and variables

### Answers

- 1. C. The auto keyword can't be used as the return value of a function or as a parameter to the parameter. The value returned by a function can be assigned with auto, because it has a non-auto return type.

- 2. B. The nullptr has the bool value of false after being cast, which C++0x supports because of existing code that relies on the behavior.

- 3. C. Any variable or function declared with constexpr is implicitly treated as a const.

## Activities

- 1. Write a new version of the Circle program (Listing 21.2) that asks for a cylinder's radius and height. Calculate its area as PI * radius^2 * height.

- 2. Write a program with four overloaded square() functions that multiply a number by itself and take int, long, float, and double as their only parameter. Store the result of the function in an auto-typed variable and display it.

To see solutions to these activities, visit this book's website at http://cplusplus.com/cadenhead.org.

## Employing Object-Oriented Analysis and Design

### What You'll Learn in This Hour:

- How to analyze problems from an object-oriented perspective
- How to design your program from an object-oriented perspective
- How to apply the syntax of C++ to implement design objectives
- How to design for reusability and extensibility

### The Development Cycle

Many volumes and references have been written about the development cycle. Some propose a _waterfall_ technique, in which designers determine what the program should do. Architects determine how the program will be built, what classes will be used, and so forth. Programmers implement the design and architecture. By the time the design and architecture are given to the programmer, they are complete; all the programmer needs to do is implement the required functionality.

Even if the waterfall technique worked, it would probably be a poor technique for writing good programs. As the programmer proceeds, there is a necessary and natural feedback between what has been written so far and what remains to be done. While it is true that good C++ programs are designed in great detail before a line of code is written, it is not true that design remains unchanged throughout the cycle.

The amount of design that must be finished up front, before programming begins, is a function of the size of the program. A highly complex effort, involving dozens of
