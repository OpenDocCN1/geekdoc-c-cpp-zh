# # Chapter 6: Math Operators

The important thing to remember when it comes to math and programming is that the computer does the work. You just have to copy the equation down properly. To do so, you need to know a few math operators, plus some other C language rules and procedures. In this chapter, we will review the basic Math operators and how they are used. Also explored are the increment and decrement operators, plus a few notes on the order of precedence, which determines which part of an equation is evaluated first.

The C language uses four basic symbols for the four basic math operators: addition, subtraction, multiplication, and division. These should be familiar to you, especially if you’ve used spreadsheets. The asterisk is used for multiplication, and that’s because symbol is not available on the keyboard; please don’t use the letter x.

Similarly, the division symbol is not found on the standard computer keyboard, so a slash is used instead. Two additional operators are increment and decrement. These are single operators despite using two characters. These operators serve a useful purpose when dealing with loops, which is a topic covered in a later chapter.

Math Operators:

+   - + 	 Addition
+   - - 	 Subtraction
+   - * 	 Multiplication
+   - / 	 Division

Additional math operators:

+   - ++ 	 Increment, to add one to a variable
+   - -- 	 Decrement, to subtract one to a variable

Remember:

+   - Use * instead of x
+   - Use / instead of ÷

In C, the calculation goes on the right. The result is then assigned to a variable on the left. Or the result could be used immediately, as in the `printf` function show below:

+   - var = 888 + 111;
+   - printf("That's %d months!\n", age * 12);

Take a look at the code below: