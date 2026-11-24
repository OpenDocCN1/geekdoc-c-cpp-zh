+   1.10 Area of a triangle is given by the formula
+   A = √(S(S-a)(S-b)(S-c))
+   Where a, b and c are sides of the triangle and 2S = a + b + c. Write a program to compute the area of the triangle given the values of a, b and c.

+   1.11 Distance between two points (x1, y1) and (x2, y2) is governed by the formula
+   D² = (x2 - x1)² + (y2 - y1)²
+   Write a program to compute D given the coordinates of the points.

+   1.12 A point on the circumference of a circle whose center is (o, o) is (4,5). Write a program to compute perimeter and area of the circle. (Hint: use the formula given in the Ex. 1.11)

+   1.13 The line joining the points (2,2) and (5,6) which lie on the circumference of a circle is the diameter of the circle. Write a program to compute the area of the circle.

+   1.14 Write a program to display the equation of a line in the form
+   ax + by = c
+   for a = 5, b = 8 and c = 18.

+   1.15 Write a program to display the following simple arithmetic calculator
+   x = [ ] y = [ ]
+   sum = [ ] Difference = [ ]
+   Product = [ ] Division = [ ]

# Constants, Variables, and Data Types

# 2.1 INTRODUCTION

A programming language is designed to help process certain kinds of data consisting of numbers, characters and strings and to provide useful output known as information. The task of processing of data is accomplished by executing a sequence of precise instructions called a program. These instructions are formed using certain symbols and words according to some rigid rules known as syntax rules (or grammar). Every program instruction must confirm precisely to the syntax rules of the language.
Like any other language, C has its own vocabulary and grammar. In this chapter, we will discuss the concepts of constants and variables and their types as they relate to C programming language.

# 2.2 CHARACTER SET

The characters that can be used to form words, numbers and expressions depend upon the computer on which the program is run. However, a subset of characters is available that can be used on most personal, micro, mini and mainframe computers. The characters in C are grouped into the following categories:

+   1. Letters
+   2. Digits
+   3. Special characters
+   4. White spaces

The entire character set is given in Table 2.1.
The compiler ignores white spaces unless they are a part of a string constant. White spaces may be used to separate words, but are prohibited between the characters of keywords and identifiers.