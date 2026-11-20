# SUMMARY

In this chapter, you learned about the basics of program structure. You should have a good grasp of how functions are defined, how data can be passed to a function, and how results are returned to a calling program. Functions are fundamental to programming in C++, so everything you do from here on will involve using multiple functions in a program.

The use of references as arguments is a very important concept, so make sure you are confident about using them. You'll see a lot more about references as arguments to functions when you look into object-oriented programming.

# EXERCISES

You can download the source code for the examples in the book and the solutions to the following exercises from www.wrox.com.

+   1. The **factorial** of 4 (written as 4!) is 4*3*2*1 = 24, and 3! is 3*2*1 = 6, so it follows that 4! = 4*3!, or more generally:
+   
+      fact(n) = n*fact(n - 1)
+   
+      The limiting case is when n is 1, in which case, 1! = 1. Write a recursive function that calculates factorials, and test it.

+   2. Write a function that swaps two integers, using pointers as arguments. Write a program that uses this function and test that it works correctly.

+   3. The trigonometry functions (sin(), cos(), and tan()) in the standard cmath library take arguments in radians. Write three equivalent functions, called sind(), cosd(), and tand(), which take arguments in degrees. All arguments and return values should be type double.

+   4. Write a native C++ program that reads a number (an integer) and a name (less than 15 characters) from the keyboard. Design the program so that the data entry is done in one function, and the output in another. Keep the data in the main program. The program should end when zero is entered for the number. Think about how you are going to pass the data between functions — by value, by pointer, or by reference?

+   5. (Advanced) Write a function that, when passed a string consisting of words separated by single spaces, returns the first word; calling it again with an argument of NULL returns the second word, and so on, until the string has been processed completely, when NULL is returned. This is a simplified version of the way the native C++ run-time library routine strtok() works. So, when passed the string 'one two three', the function returns you 'one', then 'two', and finally 'three'. Passing it a new string results in the current string being discarded before the function starts on the new string.