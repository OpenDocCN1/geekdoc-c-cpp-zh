# P4.3 Write programs that read a line of input as a string and print

+   a. Only the uppercase letters in the string.
+   b. Every second letter of the string.
+   c. The string, with all vowels replaced by an underscore.
+   d. The number of digits in the string.
+   e. The positions of all vowels in the string.

# P4.4 Complete the program in How To 4.1 on page 182. Your program should read twelve temperature values and print the month with the highest temperature.

# P4.5 Write a program that reads a set of floating-point values. Ask the user to enter the values, then print

+   • the average of the values.
+   • the smallest of the values.
+   • the largest of the values.
+   • the range, that is, the difference between the smallest and largest.

# P4.6 Translate the following pseudocode for finding the minimum value from a set of inputs into a Python program

```
Set a Boolean variable “first” to true.
While another value has been read successfully
  If first is true
    Set the minimum to the value.
    Set first to false.
  Else if the value is less than the minimum
    Set the minimum to the value.
Print the minimum.
```

# P4.7 Translate the following pseudocode for randomly permuting the characters in a string into a Python program

![](bbox=[0.105, 0.601, 0.25, 0.7])

```
Read a word.
Repeat len(word) times
  Pick a random position i in the word, but not the last position.
  Pick a random position j > i in the word.
  Swap the letters at positions j and i.
Print the word.
```

To swap the letters, construct substrings as follows:

![](bbox=[0.383, 0.733, 0.805, 0.76])

Then replace the string with
first + word[j] + middle + word[i] + last

# P4.8 Write a program that reads a word and prints each character of the word on a separate line. For example, if the user provides the input “Harry”, the program prints

```
H
a
r
r
y
```