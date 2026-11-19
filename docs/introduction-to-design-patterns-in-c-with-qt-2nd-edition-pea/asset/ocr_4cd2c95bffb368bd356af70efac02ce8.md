to get the value from the user and a QMessageBox to display the result. After that, it should print out a table of Celsius to Fahrenheit values from 0 to 100 by increments of 5, to the console output.

+   2. If you #include <cstdlib>, you can use the `rand()` function, which generates a sequence of uniformly distributed pseudo-random `long int` values in the range 0 to `RAND_MAX`. It works by computing the next number in its sequence from the last number that it generated. The function call `rand(unsigned int seed)` sets the first value of the sequence that `rand()` generates to `seed`. Write a short program that tests this function. Ask the user to supply the `seed` from the keyboard and then generate a list of pseudo-random numbers.

+   3. If you want your program's behavior to change each time you run it, you can use `srand(time(0))` to seed the `rand()` function. Because the function call `time(0)` returns the number of seconds since some initial starting point, the `seed` will be different each time you run the program. This enables you to write programs that have usefully unpredictable behavior patterns.
+   There is no particular advantage to calling `srand()` more than once when you execute your program. In fact, because a computer can do many things in a single second, repeated calls to `srand()` might even reduce the apparent randomness of your program.
+   Write a program that simulates a dice game that the user can play with the computer. Here are the rules to apply to your game:
+   * The game is about repeated “throws” of a pair of dice.
+   * Each die has six faces, numbered 1 through 6.
+   * A throw results in a number that is the total of the two top faces.
+   * The first throw establishes the player’s number.
+   * If that number is 7 or 11, the player automatically wins.
+   * If that number is 2, the player automatically loses.
+   * Otherwise, the player continues throwing until she wins (by matching her number) or loses (by throwing a 7 or an 11).

+   4. Write a program that accepts two values from the user (customer): the total purchase amount and the amount submitted for payment.