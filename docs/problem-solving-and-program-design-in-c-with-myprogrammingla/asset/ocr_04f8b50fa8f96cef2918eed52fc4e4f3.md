syntax error
a violation of the
C grammar rules,
detected during
program translation
(compilation)

When the compiler detects an error, the computer displays an error message, which indicates that you have made a mistake and what the likely cause of the error might be. Unfortunately, error messages are often difficult to interpret and are sometimes misleading. As you gain experience, you will become more proficient at locating and correcting errors.

Three kinds of errors—syntax errors, run-time errors, and logic errors—can occur, as discussed in the following sections.

# Syntax Errors

A syntax error occurs when your code violates one or more grammar rules of C and is detected by the compiler as it attempts to translate your program. If a statement has a syntax error, it cannot be translated and your program will not be executed.

Figure 2.16 shows a compiler listing of the miles-to-kilometers conversion program. A compiler listing is a listing created by the compiler during program translation that shows each line of the source program (preceded by a line number) and any syntax errors detected by the compiler. For this particular compiler, errors are indicated by lines that begin with five asterisks. The program contains the following syntax errors:

+   - Missing semicolon at the end of the variable declaration (in line 271)
+   - Undeclared variable miles (detected in lines 275 and 278)
+   - Last comment is not closed because of blank in /* close-comment sequence (in line 290)

The actual formats of the listing and the error messages produced by a compiler may differ from those in Fig. 2.16. Indeed, many C compilers do not produce a listing at all, but merely display messages. In this listing, whenever an error is detected, the compiler displays a line starting with five asterisks followed by the error message. Notice that the line marked for an error is not always the line containing the programmer’s mistake. (For example, the error occurring in line 271 is marked after line 274.)

The compiler attempts to correct errors wherever it can. Look at line 271 in the listing: it is missing a semicolon at the end. The compiler cannot be sure that this semicolon is missing until it processes the printf symbol on line 274. Because the printf is not a comma or a semicolon, the compiler then knows that the variable declaration statement begun on line 271 is not being continued to another line.

We see several cases in this listing where one mistake of the programmer leads to the generation of multiple error messages. For example, the missing declaration for variable miles causes an error message to be printed each time miles is used in the program. This message would also occur if we remembered to declare miles but mistyped it (perhaps as miles) in the declaration statement. The missing declaration for miles also causes the second error message on line 275. Because the address-of operator must have a variable as its operand, the fact that miles is not declared as a variable makes it an invalid operand.