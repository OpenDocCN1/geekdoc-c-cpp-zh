# Exercises

# Exercise 1

Let X and Y be any two sets, and let |X| and |Y| be their sizes.
What is the size of each of the following sets? If you cannot determine the answer
exactly, try to give upper and lower bounds.

+   a. X U Y
+   b. X \ Y
+   c. X^c
+   d. X^c

# Exercise 2

Give the ML type corresponding to each of the following sets:

+   a. [true,false]
+   b. [true,false] -> [true,false]
+   c. [(true,true), (true,false), (false,true), (false,false)]

# Exercise 3

Investigate and report on these array varieties. Describe your findings
fully, and don't forget to discuss representation issues and supported operations.

+   a. Arrays in the language SNOBOL4.
+   b. Associative arrays in Perl.
+   c. Arrays in APL.

# Exercise 4

Suppose there are three variables X, Y, and Z with these types:

+   X: integer that is divisible by 3
+   Y: integer that is divisible by 12
+   Z: integer

For each of the following assignments, knowing nothing about the values of the
variables except their types, answer whether a language system can tell before run-
ning the program whether the assignment is safe? Why or why not?

+   a. X := Y
+   b. Y := X
+   c. Y := Y + 1
+   d. Z := X
+   e. X := Z
+   f. X := X + 3
+   g. X := X + Y

# Exercise 5

Design programming-language type constructors based on set inter-
section and set complement. What would the representations and sets of supported
operations be like? Why do you think programming languages do not usually have
such types?