+   12. What is the difference between character I/O and binary I/O?
+   13. Give an example of when it would probably be beneficial to use a binary file instead of a text file.
+   14. Give two examples where a stringstream can be useful.
+   15. What is a file position?
+   16. What happens if you position a file position beyond the end of file?
+   17. When would you prefer line-oriented input to type-specific input?
+   18. What does isalnum(c) do?

# Terms

+   binary character classification decimal defaultfloat file positioning fixed hexadecimal irregularity line-oriented input manipulator nonstandard separator noshowbase octal output formatting regularity scientific setprecision() showbase

# Exercises

+   1. Write a program that reads a text file and converts its input to all lower case, producing a new file.
+   2. Write a program that given a file name and a word outputs each line that contains that word together with the line number. Hint: getline().
+   3. Write a program that removes all vowels from a file (“disemvowels”). For example, Once upon a time! becomes nc pn tm!. Surprisingly often, the result is still readable; try it on your friends.
+   4. Write a program called multi_input.cpp that prompts the user to enter several integers in any combination of octal, decimal, or hexadecimal, using the 0 and 0x base suffixes; interprets the numbers correctly; and converts them to decimal form. Then your program should output the values in properly spaced columns like this:
+   0x43 hexadecimal converts to 67 decimal
+   0123 octal converts to 83 decimal
+   65 decimal converts to 65 decimal
+   5. Write a program that reads strings and for each string outputs the character classification of each character, as defined by the character classification functions presented in §11.6. Note that a character can have several classifications (e.g., x is both a letter and an alphanumeric).
+   6. Write a program that replaces punctuation with whitespace. Consider . (dot), ; (semicolon), , (comma), ? (question mark), - (dash), ’ (single