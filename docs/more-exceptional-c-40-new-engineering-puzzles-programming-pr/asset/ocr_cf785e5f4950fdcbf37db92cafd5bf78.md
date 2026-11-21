I. This calls #5 (T is double). #5 provides an overload of g(), where the first parameter is a pointer to the same type as the second parameter. Only a few more to go:

g( c & d ); // j

J. Clearly by now), we are asking for #4 (T is double).

g( d, & i ); // k

K. Several other overloads are close, but only #1 fills the bill here (T1 is double, T2 is int*).

And finally:

g( & i, & i ); // 1

L. This calls #3 (T is int*), which is the closest overload even though some of the others explicitly mention a pointer parameter.

The good news is that modern compilers generally have good template support so that you can make use of features like the above more reliably and portably than in the past.

The (potential) bad news is that if you got all the answers right, you may know the rules better than your current compiler does.

# ITEM 11: MASTERMIND DIFFICULTY: 8

To conclude this section, this puzzle offers some fun and lighthearted code techniques, but also gives you practice building your own function objects and reusing the standard library's built-in algorithm facilities.

Write a program that plays simplified Mastermind, using only standard library containers, algorithms, and streams. Usually, this book's goal is to demonstrate strict and sound software engineering. This time, just for some fun, the challenge is a bit more and lightweighted. Use as few ifs, whiles, fors, and other keywords as possible, and have the program take up as few statements as possible. For this one Item, dense code is okay.

# Simplified Rules Summary

To start the game, the program randomly chooses a string of four pegs in some internal order. Each peg can be one of three colors: red (R), green (G), or blue (B). For example, the program might pick "RRBB" or "GGGG" or "BRGG".

The player makes successive guesses until he figures out the order. For each guess, the program tells the player two numbers. The first is the number of pegs that are the