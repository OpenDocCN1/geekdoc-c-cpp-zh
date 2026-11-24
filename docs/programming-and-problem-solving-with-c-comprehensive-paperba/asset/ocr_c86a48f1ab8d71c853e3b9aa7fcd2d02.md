+   I <-> V
+   J <-> W
+   K <-> X
+   L <-> Y
+   M <-> Z

Thus, the translation of the word JULIUS using ROT13 would be WHYYHF. Write a C++ program that asks the user for the name of an input file and translates the contents of that input file using ROT13. Your main function should be responsible for reading the input file and coordinating calls to a function named Rot13 that will do the translation for each character and WriteTranslatedChar that will write the translated character to a secondary file. The Rot13 function should be defined with a reference parameter that will be the initial character as input and the translated character as output. The second function named WriteTranslatedChar will have two parameters, the translated character and a reference to an ifstream data type for a secondary file named “output.rot13”, and write that translated character to this file.

+   3. In mathematics, the Fibonacci numbers are the series of numbers that exhibit the following pattern:

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, ...

In mathematical notation the sequence $F_n$ of Fibonacci numbers is defined by the following recurrence relation:

$F_n = F_{n-1} + F_{n-2}$

With the initial values of $F_0 = 0$ and $F_1 = 1$. Thus, the next number in the series is the sum of the previous two numbers. Write a program that asks the user for a positive integer $N$ and generates the Nth Fibonacci number. Your main function should handle user input and pass that data to a function called Fib that takes an integer value $N$ as input and a reference parameter that is assigned the Nth Fibonacci number.

+   4. Consider the following maze:

![](bbox=[0.1, 0.64, 0.63, 0.95])