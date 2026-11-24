b. if (grade.gradeLetter >= 'A' && grade.gradeLetter <= 'D')

c. grade.gradeNumber = 4 - int(grade.gradeLetter - 'A');

+   18. Assigning the value NULL to a pointer causes it to point to nothing. True or false?

+   19. A reference variable can be reassigned a new address value at any time. True or false?

# ■ Programming Warm-Up Exercises 1. Declare an enumeration type consisting of the nine planets in their order by distance from the Sun (Mercury first, Pluto last).

+   2. Write a value-returning function that converts the name of a planet given as a string parameter to a value of the enumeration type declared in Exercise 1. If the string isn't a proper planet name, return "EARTH".

+   3. Write a value-returning function that converts a planet of the enumeration type declared in Exercise 1 into the corresponding string. The planet is an input parameter and the string is returned by the function. If the input is not a valid planet, return "Error".

+   4. Write a For statement that prints out the names of the planets in order, using the enumeration type declared in Exercise 1 and the function declared in Exercise 3.

+   5. Declare a struct type, Time, that represents an amount of time consisting of minutes and seconds.

+   6. Write statements that assign the time 6 minutes and 54 seconds to a variable, someTime, of type Time, as declared in Exercise 5.

+   7. Declare a struct type, Song, that represents a song entry in an MP-3 library. It should have fields for title, album, artist, playing time in minutes and seconds (use the type declared in Exercise 5), and music category. The music category is represented by an enumeration type called Category.

+   8. Write statements to declare a variable called mySong of type Song, and assign it a set of values. For the playing time, use the variable someTime declared in Exercise 6. Make up values for the other fields. Assume that the enumeration type Category includes any song category that you wish to use.

+   9. Write a statement to output the playing time from mySong, as declared in Exercise 8, in the format mm:ss.

+   10. Write a declaration of a union type called Temporal that can hold a time