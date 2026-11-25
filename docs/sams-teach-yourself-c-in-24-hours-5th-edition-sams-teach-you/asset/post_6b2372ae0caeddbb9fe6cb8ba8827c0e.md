
In the rate statement, the expression 500 / 3.0 produces a double because one of the operands is a double value.

This works with the return value of functions, as well:

```
auto score = calculateScore();
```

The return type of the function is the return type of the score variable.

auto is not a new data type in C++. The compiler determines the type and it's as if the following statements were encountered:

```
int index = 3;
float gpa = 2.25f;
double rate = 500 / 3.0;
```

Because of how auto works, it's not permitted to declare an auto-typed variable without assigning it a value at initialization.

There are a few limitations, as well. An array cannot use auto, and it cannot be used as a function's parameter or return type. None of the following statements compile:

```
auto ages[]={9, 11, 15};
int check(auto x);
auto printFile(int copies);
```

The auto keyword cannot be used to define class member variables or in struct structures either, unless it is a static member.

Multiple variables can be assigned with an auto keyword as long as every one of the variables has the same data type.

```
auto a = 86, b = 75, c = 300;
```

The Combat program (Listing 21.3) calculates combat statistics such as those for a character in a videogame.

### LISTING 21.3 The Full Text of Combat.cpp

```
#include <iostream>

int main()
{
    // define character values
    auto strength;
    auto accuracy;
    auto dexterity;

  // define constants
  const auto maximum = 50;

  // get user input
  std::cout << "\nEnter strength (1-100): ";
    std::cin >> strength;

    std::cout << "Enter accuracy (1-50): ";
    std::cin >> accuracy;

    std::cout << "Enter dexterity (1-50): ";
    std::cin >> dexterity;

    // calculate character combat stats
    auto attack = strength * (accuracy / maximum);
    auto damage = strength * (dexterity / maximum);

    std::cout << "Attack rating: " << attack << "\n";
    std::cout << "Damage rating: " << damage << "\n";
}
```

This program displays output such as the following:

```
Enter strength (1-100): 80
Enter accuracy (1-50): 45.5
Enter dexterity (1-50): 24
Attack rating: 72.8
Damage rating: 38.4
```

In lines 14–21, the user is asked to enter three attributes: the character's strength, accuracy, and dexterity. In lines 24–25, these are plugged in to formulas to calculate an attack rating and damage rating. If this code were part of a game, the values would be used when the character engages in combat.

All six variables in the program make use of the auto keyword, so users enter integers they are treated as int variables. If users enter floating-point values, they're treated as double.

Run the program several times with different types of numeric input to see how the answers change in numeric format.

> There already was an auto keyword in C++ prior to version C++0x. It was supposed to be used to indicate that a variable was local in scope. The developers of C++ inspected millions of lines of code and found only a handful of uses, most of which were in test suites. They decided the keyword was redundant and useless and replaced it with this new functionality.
> Any code that relies on the old meaning of auto will not work in C++0x.

## New for Loop

One disadvantage of C++ relative to languages such as Java is the amount of code required to do one of the most common tasks in programming. When you iterate through the elements of an array or another list, the code is verbose and inelegant.

C++0x adds a new for loop that's much easier for this task.

The for statement has two sections separated by a colon (:). The first is a reference that holds the value of the list or list element. The second is the name of the list.

The following code multiplies every element of an array by 3 and displays the result:

```
int positions[5] = {4, 3, 10, 25, 8};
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

A. One of the biggest is when you're mistaken about what data type is being assigned by the statement. A common blunder in C++ is to assume that the literal 3.5 is a float literal. It's actually a double. So if you created an auto-typed variable using a value like that and you don't realize it's a double, you could make assumptions about how you can use the variable in a program.

Q. When will C++0x be finished?

A. At the time of this writing, C++0x has been published as a final committee draft and is supposed to be out at the end of 2011. However, that estimate is coming from the same folks who once believed it would be done by 2008 or 2009. They're clearly following the standards of the old Paul Masson wine commercial, "We will sell no wine before its time." The publication of the final committee draft meant that the C++ standards body was no longer considering new features, a big step toward the final release. But the group doing the work only meets three times a year for 6 days, so if a meeting does not reach agreement on issues, it pushes the process back another 4 months. Although it's possible C++0x will be a Christmas present in 2011, a more likely estimate is that it will be here by mid-2012.

Q. Who invented the crossword puzzle?

A. The crossword puzzle was devised by Arthur Wynne in 1913 for the New York World newspaper. The first one was published on December 21, 1913, and described as a "Word-Cross." Wynne created new puzzles each week for the newspaper. His puzzles had the same rules as current crossword puzzles but an unusual shape. Words criss-crossed each other on a diamond shaped grid with black squares in the middle. Wynne quickly settled on a rectangular shape and the name "Cross-Word." Eleven years later in 1924, fledgling book publishers Dick Simon and Lincoln Schuster introduced crosswords to an international audience by issuing a collection of New York World puzzles that became a bestseller. The first crossword puzzle is available online at http://www.thinks.com/crosswords/first2.htm. If you can figure out a seven-letter word for "a written acknowledgment" that starts with R, I'd appreciate the help.

## Workshop

Now that you've spent an hour on the future of C++, answer a few questions and undertake exercises to see how much knowledge you brought back to the present.

## Quiz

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

## Answers

- 1. C. The auto keyword can't be used as the return value of a function or as a function parameter. The value returned by a function can be assigned with auto, because it has a non-auto return type.

- 2. B. The nullptr has the bool value of false after being cast, which C++0x supports because of existing code that relies on the behavior.

- 3. C. Any variable or function declared with constexpr is implicitly treated as a const.
