# Checkpoint

+   10.1 Write a short description of each of the following functions:
+   isalpha
+   isalnum
+   isdigit
+   islower
+   isprint
+   ispunct
+   isupper
+   isspace
+   toupper
+   tolower

+   10.2 Write a statement that will convert the contents of the char variable big to lowercase. The converted value should be assigned to the variable little.

+   10.3 Write an if statement that will display the word "digit" if the variable ch contains a numeric digit. Otherwise, it should display "Not a digit."

+   10.4 What is the output of the following statement?
+   cout << toupper(tolower('A'));

+   10.5 Write a loop that asks the user "Do you want to repeat the program or quit? (R/Q) ". The loop should repeat until the user has entered an R or Q (either uppercase or lowercase).

# 10.3 Review of the Internal Storage of C-Strings

CONCEPT: In C++, a C-string is a sequence of characters stored in consecutive memory locations, terminated by a null character.

In this section we will discuss strings, string literals, and C-strings. Although you have previously encountered these terms, make sure you understand what each means and the differences between them.

String is a generic term that describes any consecutive sequence of characters. A word, a sentence, a person's name, and the title of a song are all strings. In a program, a string may be constant or variable in nature, and may be stored in a variety of ways.

A string literal or string constant is the literal representation of a string in a program. In C++, string literals are enclosed in double quotation marks, such as:

> "What is your name?"

The term C-string describes a string whose characters are stored in consecutive memory locations and are followed by a null character, or null terminator. Recall that a null character or null terminator is a byte holding the ASCII code 0. For example, Figure 10-1 illustrates how the string "Bailey" is stored in memory, as a C-string.