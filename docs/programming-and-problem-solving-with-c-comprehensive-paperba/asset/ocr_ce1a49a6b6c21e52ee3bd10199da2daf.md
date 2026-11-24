# Programming Warm-Up Exercises

+   1. Declare an enumeration type consisting of the nine planets in their order by distance from the Sun (Mercury first, Pluto last).

+   2. Write a value-returning function that converts the name of a planet given as a `string` parameter to a value of the enumeration type declared in Exercise 1. If the string isn't a proper planet name, return "EARTH".

+   3. Write a value-returning function that converts a planet of the enumeration type declared in Exercise 1 into the corresponding string. The planet is an input parameter and the string is returned by the function. If the input is not a valid planet, return "Error".

+   4. Write a `for` statement that prints out the names of the planets in order, using the enumeration type declared in Exercise 1 and the function declared in Exercise 3.

+   5. Declare a `struct` type, `Time`, that represents an amount of time consisting of minutes and seconds.

+   6. Write statements that assign the time 6 minutes and 54 seconds to a variable, `someTime`, of type `Time`, as declared in Exercise 5.

+   7. Declare a `struct` type, `Song`, that represents a song entry in an MP-3 library. It should have fields for title, album, artist, playing time in minutes and seconds (use the type declared in Exercise 5), and music category. The music category is represented by an enumeration type called `Category`.

+   8. Write statements to declare a variable called `mySong` of type `Song`, and assign it a set of values. For the playing time, use the variable `someTime` declared in Exercise 6. Make up values for the other fields. Assume that the enumeration type `Category` includes any song category that you wish to use.

+   9. Write a statement to output the playing time from `mySong`, as declared in Exercise 8, in the format `mm:ss`.

+   10. Write a declaration of a `union` type called `Temporal` that can hold a time represented as a string, as an integer, or as a value of type `Time`, as declared in Exercise 5.

+   11. Write the declaration of a variable called `shift` of type `Temporal`, as declared in Exercise 10, and a statement that assigns the value of `someTime`, as declared in Exercise 6, to `shift`.

+   12. Declare a pointer variable `intPointer` and initialize it to point to an `int` variable named `someInt`. Write two assignment statements, the first of which stores the value 451 directly into `someInt`, and the second of which indirectly stores 451 into the variable pointed to by `intPointer`.

# Programming Problems

+   1. Programming Problem 4 in Chapter 5 asked you to write a C++ program that asks the user to enter his or her weight and the name of a planet. In Chapter 7, Programming Problem 2 asked you to rewrite the program using a `switch` statement. Now, rewrite the program so it uses an enumerated type to represent the planet.

For ease of reference, the information for the original problem is repeated here. The following table gives the factor by which the weight must be multiplied for each planet. The program should output an error message if the user doesn't input a correct planet name. The prompt and the error message should make it clear to the user how a planet