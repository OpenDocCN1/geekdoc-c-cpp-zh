otherwise. Here, “increasing” means “strictly increasing”, with each value larger than its predecessor. The sequence 3 4 4 would not be considered increasing.

+   P3.6 Repeat Exercise P3.5, but before reading the numbers, ask the user whether increasing/decreasing should be “strict” or “lenient”. In lenient mode, the sequence 3 4 4 is increasing and the sequence 4 4 4 is both increasing and decreasing.

+   P3.7 Write a program that reads in three integers and prints “in order” if they are sorted in ascending or descending order, or “not in order” otherwise. For example,
+   1 2 5 in order
+   1 5 2 not in order
+   5 2 1 in order
+   1 2 2 in order

+   P3.8 Write a program that reads four integers and prints “two pairs” if the input consists of two matching pairs (in some order) and “not two pairs” otherwise. For example,
+   1 2 2 1 two pairs
+   1 2 2 3 not two pairs
+   2 2 2 2 two pairs

+   P3.9 Write a program that reads a temperature value and the letter C for Celsius or F for Fahrenheit. Print whether water is liquid, solid, or gaseous at the given temperature at sea level.

+   P3.10 The boiling point of water drops by about one degree Celsius for every 300 meters (or 1,000 feet) of altitude. Improve the program of Exercise P3.9 to allow the user to supply the altitude in meters or feet.

+   P3.11 Add error handling to Exercise P3.10. If the user provides an invalid unit for the altitude, print an error message and end the program.

+   P3.12 Write a program that translates a letter grade into a number grade. Letter grades are A, B, C, D, and F, possibly followed by + or -. Their numeric values are 4, 3, 2, 1, and 0. There is no F+ or F-. A+ increases the numeric value by 0.3, however, an A- has value 4.0.
+   Enter a letter grade: B-
+   The numeric value is 2.7.

+   P3.13 Write a program that translates a number between 0 and 4 into the closest letter grade. For example, the number 2.8 (which might have been the average of several grades) would be converted to B-. Break ties in favor of the better grade; for example 2.85 should be a B.

+   P3.14 Write a program that takes user input describing a playing card in the following shorthand notation:
+   A Ace
+   2 ... 10 Card values
+   J Jack
+   Q Queen
+   K King
+   D Diamonds
+   H Hearts
+   S Spades
+   C Clubs