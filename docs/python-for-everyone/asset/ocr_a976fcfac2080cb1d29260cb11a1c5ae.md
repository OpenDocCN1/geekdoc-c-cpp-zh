+   ### R5.13 Consider the following function that is intended to swap the values of two integers:
+   
+   ```python
+   def main() :
+       x = 3
+       y = 4
+       falseSwap(x, y)
+       print(x, y)
+   
+   def falseSwap(a, b) :
+       temp = a
+       a = b
+       b = temp
+   ```
+   
+   Why doesn't the falseSwap function swap the contents of x and y?

+   ### R5.14 Give pseudocode for a recursive function for printing all substrings of a given string. For example, the substrings of the string "rum" are "rum", "ru", "um", "r", "u", "m", and the empty string. You may assume that all letters of the string are different.

+   ### R5.15 Give pseudocode for a recursive function that sorts all letters in a string. For example, the string "goodbye" would be sorted into "bdegooy".

# PROGRAMMING EXERCISES

+   ### P5.1 Write the following functions and provide a program to test them.
+   
+   a. def smallest(x, y, z) (returning the smallest of the arguments)
+   
+   b. def average(x, y, z) (returning the average of the arguments)

+   ### P5.2 Write the following functions and provide a program to test them.
+   
+   a. def allTheSame(x, y, z) (returning true if the arguments are all the same)
+   
+   b. def allDifferent(x, y, z) (returning true if the arguments are all different)
+   
+   c. def sorted(x, y, z) (returning true if the arguments are sorted, with the smallest one coming first)

+   ### P5.3 Write the following functions.
+   
+   a. def firstDigit(n) (returning the first digit of the argument)
+   
+   b. def lastDigit(n) (returning the last digit of the argument)
+   
+   c. def digits(n) (returning the number of digits of the argument)
+   
+   For example, firstDigit(1729) is 1, lastDigit(1729) is 9, and digits(1729) is 4. Provide a program that tests your functions.

+   ### P5.4 Write a function
+   
+   def middle(string)
+   
+   that returns a string containing the middle character in string if the length of string is odd, or the two middle characters if the length is even. For example, middle("middle") returns "dd".

+   ### P5.5 Write a function
+   
+   def repeat(string, n, delim)
+   
+   that returns the string string repeated n times, separated by the string delim. For example, repeat("ho", 3, ", ") returns "ho, ho, ho".