
return a value that clients are likely to use directly. For one thing, the value of `RAND_MAX` depends on the hardware and software environment. On most systems, it is defined to be the largest positive integer, which is typically 2,147,483,647, but it may have different values on different systems. Moreover, even if you could count on `RAND_MAX` having that particular value, there are few (if any) applications where what you need is a random number between 0 and 2,147,483,647. As a client, you are much more likely to want values that fall into some other range, usually much smaller. For example, if you are trying to simulate flipping a coin, you want a function that has only two outcomes: heads and tails. Similarly, if you are trying to represent rolling a die, you need to produce a random integer between 1 and 6. If you are trying to simulate processes in the physical world, you will often need to produce random values over continuous range, where the result needs to be represented as a `double` rather than an `int`. If you could design an interface that was better suited to the needs of such clients, that interface would be much more flexible and easy to use.

Another reason to design a higher-level interface is that using the low-level functions from `<cstdlib>` introduces several complexities—as you will discover when you turn your attention to the implementation—that clients would be happy to ignore. Part of your job as an interface designer is to hide that complexity from clients as much as possible. Defining a higher-level `random.h` interface makes that possible, because all the complexity can be localized within the implementation.

## Choosing the right set of functions

As an interface designer, one of your primary challenges is choosing what functions to export. Although interface design turns out to be more of an art than a science, there are some general principles you can apply, including those outlined in section 2.7. In particular, the functions you export through `random.h` should be simple and should hide as much of the underlying complexity as possible. They should also provide the functionality necessary to meet the needs of a wide range of clients, which means that you need to have some idea of what operations clients are likely to need. Understanding those needs depends in part on our own experience, but often requires interacting with potential clients to get a better sense of their requirements.

From my own experience with programming, I know that the operations clients expect from an interface like `random.h` include the following:

- The ability to select a random integer in a specified range. If you want, for example, to simulate the process of rolling a standard six-sided die, you need to choose a random integer between 1 and 6.
- The ability to choose a random real number in a specified range. If you want to position an object at a random point in space, you would need to choose random x and y coordinates within whatever limits are appropriate to the application.
- The ability to simulate a random event with a specific probability. If you want to simulate flipping a coin, you want to generate the value heads with probability 0.5, which corresponds to 50 percent of the time.

Translating these conceptual operations into a set of function prototypes is a relatively straightforward task. The first three functions—randomInteger, randomReal, and randomChance—in the random.h interface correspond to these three operations. The complete interface, which also exports a function called setRandomSeed that will be described later in the chapter, appears in Figure 2-11.

As you can see from either the comments or the prototype in Figure 2-11, the randomInteger function takes two integer arguments and returns an integer in that range. If you want to simulate a die roll, you would call

```
randomInteger(1, 6)
```

To simulate a spin on a European roulette wheel (American wheels have both a 0 and a 00 slot in addition to the numbers from 1 to 36), you would call

```
randomInteger(0, 36)
```

The function randomReal is conceptually similar to randomInteger. It takes two floating-point values, low and high, and returns a floating-point value r subject to the condition that low ≤ r < high. For example, calling randomReal(0, 1) returns a random number that can be as small as 0 but is always strictly less than 1.

In mathematics, a range of real numbers that can be equal to one endpoint but not the other is called a half-open interval. On a number line, a half-open interval is marked using an open circle to show that the endpoint is excluded, like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_105_0.png)

In mathematics, the standard convention is to use square brackets to indicate closed ends of intervals and parentheses to indicate open ones, so that the notation [0, 1) indicates the half-open interval corresponding to this diagram.

The function randomChance is used to simulate random events that occur with some fixed probability. To be consistent with the conventions of statistics, a probability is represented as a number between 0 and 1, where 0 means that the event never occurs and 1 means that it always does. Calling randomChance(p) returns true with probability p. Thus, calling randomChance(0.75) returns true 75 percent of the time.

## FIGURE 2-11 Interface for the random number library

```
/* 
 * File:   random.h
 *
 * This interface exports functions for generating pseudorandom numbers.
 */

#ifndef _random_h
#define _random_h

/*
 * Function: randomInteger
 * Usage: int n = randomInteger(low, high);
 * ----------------------------------------
 * Returns a random integer in the range low to high, inclusive.
 */
int randomInteger(int low, int high);

/*
 * Function: randomReal
 * Usage: double d = randomReal(low, high);
 * ----------------------------------------
 * Returns a random real number in the half-open interval [low .. high). A
 * half-open interval includes the first endpoint but not the second, which
 * means that the result is always greater than or equal to low but
 * strictly less than high.
 */
double randomReal(double low, double high);

/*
 * Function: randomChance
 * Usage: if (randomChance(p)) . . .
 * ----------------------------------
 * Returns true with the probability indicated by p.  The argument p must
 * be a floating-point number between 0 (never) and 1 (always).  For
 * example, calling randomChance(.30) returns true 30 percent of the time.
 */
bool randomChance(double p);

/*
 * Function: setRandomSeed
 * Usage: setRandomSeed(seed);
 * ---------------------------
 * Sets the internal random number seed to the specified value.  You can
 * use this function to set a specific starting point for the pseudorandom
 * sequence or to ensure that program behavior is repeatable during the
 * debugging phase.
 */
void setRandomSeed(int seed);

#endif
```

You can use `randomChance` to simulate flipping a coin, as illustrated by the following function, which returns “heads” or “tails” with equal probability:

```cpp
string flipCoin() {
  if (randomChance(0.50)) {
    return "heads";
  } else {
    return "tails";
  }
}
```

## Constructing a client program

One of the best ways to validate the design of an interface is to write applications that use it. The program in Figure 2-12, for example, uses the `randomInteger` function to play the casino game called craps. The rules for craps appear in the comments at the beginning of the program, although you would probably want the program to explain the rules to the user as well. In this example, the printed instructions have been omitted to save space.

Although the `Craps.cpp` program is nondeterministic and will produce different outcomes each time, one possible sample run looks like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_107_0.png)

## Implementing the random number library

Up to now, this chapter has looked only at the design of the `random.h` interface. Before you can actually use that interface in a program, it is necessary to write the corresponding `random.cpp` implementation. All you know at this point is that you have a function `random` in the `<cstdlib>` library that generates a random integer between 0 and a positive constant called `RAND_MAX`, which is some point on a number line that looks like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_107_1.png)
