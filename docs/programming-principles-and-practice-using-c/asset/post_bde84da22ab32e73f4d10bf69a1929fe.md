
6. Write a program, using the same input loop, convert spelled-out numbers into their digit form, e.g., the input seven gives the output 7.

- 7. Modify the “mini calculator” from exercise 5 to accept (just) single-digit numbers written as either digits or spelled out.

- 8. There is an old story that the emperor wanted to thank the inventor of the game of chess and asked the inventor to name his reward. The inventor asked for one grain of rice for the first square, 2 for the second, 4 for the third, and so on, doubling for each of the 64 squares. That may sound modest, but there wasn’t that much rice in the empire! Write a program to calculate how many squares are required to give the inventor at least 1000 grains of rice, at least 1,000,000 grains, and at least 1,000,000,000 grains. You’ll need a loop, of course, and probably an int to keep track of which square you are at, an int to keep the number of grains on the current square, and an int to keep track of the grains on all previous squares. We suggest that you write out the value of all your variables for each iteration of the loop so that you can see what’s going on.

- 9. Try to calculate the number of rice grains that the inventor asked for in exercise 8 above. You’ll find that the number is so large that it wasn’t fit in an int or a double. Observe what happens when the number gets too large to represent as an int and as a double. What is the largest number of squares for which you can calculate the exact number of grains (using an int)? What is the largest number of squares for which you can calculate the approximate number of grains (using a double)?

- 10. Write a program that plays the game “Rock, Paper, Scissors.” If you are not familiar with the game do some research (e.g., on the web using Google). Research is a common task for programmers. Use a switch-statement to solve this exercise. Also, the machine should give random answers (i.e., select the next rock, paper, or scissors randomly). Real randomness is too hard to provide just now, so just build a vector with a sequence of values to be used as “the next value.” If you build the vector into the program, it will always play the same game, so maybe you should let the user enter some values. Try variations to make it less easy for the user to guess which move the machine will make next.

- 11. Create a program to find all the prime numbers between 1 and 100. One way to do this is to write a function that will check if a number is prime (i.e., see if the number can be divided by a prime number smaller than itself) using a vector of primes in order (so that if the vector is called primes, primes[0]==2, primes[1]==3, primes[2]==5, etc.). Then write a loop that goes from 1 to 100, checks each number to see if it is a prime, and stores each prime found in a vector. Write another loop that lists the primes you found. You might check your result by comparing your vector of prime numbers with primes. Consider 2 the first prime.

- 12. Modify the program described in the previous exercise to take an input value max and then find all prime numbers from 1 to max.

- 13. Create a program to find all the prime numbers between 1 and 100. There is a classic method for doing this, called the “Sieve of Eratosthenes.” If you don’t know that method, get on the web and look it up. Write your program using this method.

- 14. Modify the program described in the previous exercise to take an input value max and then find all prime numbers from 1 to max.

- 15. Write a program that takes an input value n and then finds the first n primes.

- 16. In the drill, you wrote a program that, given a series of numbers, found the max and min of that series. The number that appears the most times in a sequence is called the mode. Create a program that finds the mode of a set of positive integers.

- 17. Write a program that finds the min, max, and mode of a sequence of strings.

- 18. Write a program to solve quadratic equations. A quadratic equation is of the form ax² + bx + c = 0

  If you don’t know the quadratic formula for solving such an expression, do some research. Remember, researching how to solve a problem is often necessary before a programmer can teach the computer how to solve it. Use doubles for the user inputs for a, b, and c. Since there are two solutions to a quadratic equation, output both x1 and x2.

- 19. Write a program where you first enter a set of name-and-value pairs, such as Joe 17 and Barbara 22. For each pair, add the name to a vector called names and the number to a vector called scores (in corresponding positions, so that if names[7]=="Joe" then scores[7]==18). Terminate input by the line “No more” (“more” will make the attempt to read another integer fail). Check that each name is unique and terminate with an error message if a name is entered twice. Write out all the (name,score) pairs, one per line.

- 20. Modify the program from exercise 19 so that when you enter a name, the program will output the corresponding score or “name not found”.

- 21. Modify the program from exercise 19 so that when you enter an integer, the program will output all the names with that score or “score not found”.

## Postscript

From a philosophical point of view, you can now do everything that can be done using a computer – the rest is details! Among other things, this shows the value of “details” and the importance of practical skills, because clearly you have barely started as a programmer. But we are serious. The tools presented in this chapter do allow you to express every computation: you have as many variables (including vectors and strings) as you want, you have arithmetic, comparisons, and you have selection and iteration. Every computation can be expressed using those primitives. You have text and numeric input and output, and every input or output can be expressed as text (even graphics). You can even organize your computations as sets of named functions. What is left for you to do is “just” to learn to write good programs, that is, to write programs that are correct, maintainable, and reasonably efficient. Importantly, you must try to learn to do so with a reasonable amount of effort.

## Errors

> > I realized that from now on a large part of my life would be spent finding and correcting my own mistakes.
> > —Maurice Wilkes, 1949

In this chapter, we discuss correctness of programs, errors, and error handling. If you are a genuine novice, you'll find the discussion a bit abstract at times and painfully detailed at other times. Can error handling really be this important? It is, and you'll learn that one way or another before you can write programs that others are willing to use. What we are trying to do is to show you what “thinking like a programmer” is about. It combines fairly abstract strategy with painstaking analysis of details and alternatives.

- 5.1 Introduction
- 5.2 Sources of errors
- 5.3 Compile-time errors
  - 5.3.1 Syntax errors
  - 5.3.2 Type errors
  - 5.3.3 Non-errors
- 5.4 Link-time errors
- 5.5 Run-time errors
  - 5.5.1 The caller deals with errors
  - 5.5.2 The callee deals with errors
  - 5.5.3 Error reporting
- 5.6 Exceptions
  - 5.6.1 Bad arguments
  - 5.6.2 Range errors
  - 5.6.3 Bad input
  - 5.6.4 Narrowing errors
- 5.7 Logic errors
- 5.8 Estimation
- 5.9 Debugging
  - 5.9.1 Practical debug advice
- 5.10 Pre- and post-conditions
  - 5.10.1 Post-conditions
- 5.11 Testing

## 5.1 Introduction

We have referred to errors repeatedly in the previous chapters, and – having done the drills and some exercises – you have some idea why. Errors are simply unavoidable when you develop a program, yet the final program must be free of errors, or at least free of errors that we consider unacceptable for it.

There are many ways of classifying errors. For example:

- Compile-time errors: Errors found by the compiler. We can further classify compile-time errors based on which language rules they violate, for example:
  - Syntax errors
  - Type errors
- Link-time errors: Errors found by the linker when it is trying to combine object files into an executable program.
- Run-time errors: Errors found by checks in a running program. We can further classify run-time errors as
  - Errors detected by the computer (hardware and/or operating system)
  - Errors detected by a library (e.g., the standard library)
  - Errors detected by user code
- Logic errors: Errors found by the programmer looking for the causes of erroneous results.
