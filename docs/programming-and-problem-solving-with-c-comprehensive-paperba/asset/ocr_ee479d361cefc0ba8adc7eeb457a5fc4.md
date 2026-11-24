# Problem-Solving Case Study

There are eight blocks of five lines that look alike. In Chapter 6, we introduce a looping statement that allows us to shorten this program considerably.
After you show the printout from this program to the organizers of the tournament, they suggest that the board would look better with the “*” character instead of “**” filling the black squares. You cheerfully agree to make this change because you know that the only difference in the program is that the value of the constant BLACK becomes “*******”.

# Testing and Debugging

+   1. Every identifier that isn’t a C++ reserved word must be declared. If you use a name that hasn’t been declared—either by creating your own declaration statements or by including a header file—you get an error message.
+   2. If you try to declare an identifier that is the same as a reserved word in C++, you get an error message from the compiler. See Appendix A for a list of reserved words.
+   3. C++ is a case-sensitive language. Two identifiers that are capitalized differently are treated as two different identifiers. The word main and all C++ reserved words use only lowercase letters.
+   4. To use identifiers from the standard library, such as cout and string, you must put a using directive near the top of your program:
+      using namespace std;
+   5. Check for mismatched quotes in char and string literals. Each char literal begins and ends with an apostrophe (a single quote). Each string literal begins and ends with a double quote.
+   6. Be sure to use only the apostrophe (’) to enclose char literals. Most keyboards also have a reverse apostrophe (`), which is easily confused with the apostrophe. If you use the reverse apostrophe, the compiler will issue an error message.
+   7. To use a double quote within a literal string, use the two symbols \" in a row. If you use just a double quote, it ends the string, and the compiler then sees the remainder of the string as an error.
+   8. In an assignment statement, be sure that the identifier to the left of = is a variable and not a named constant.
+   9. In assigning a value to a string variable, the expression to the right of = must be a string expression, a string literal, or a char.