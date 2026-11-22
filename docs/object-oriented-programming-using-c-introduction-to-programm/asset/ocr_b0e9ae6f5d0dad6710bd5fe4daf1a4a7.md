10. Run the program. Observe the output. It should look like Figure 1-18.

![](bbox=[0.2, 0.16, 0.67, 0.26])

Figure 1-18 Execution of Output1 program

29 If your output screen flashes quickly and disappears, then add #include<conio.h> at the top of your file and getch(); as the last statement in your program, before the closing curly brace. This statement pauses the program until you type a keyboard character, providing time for you to view the output.

11. Change the values assigned to the variables creditHours and gradePointAverage. Compile and run the program again. Confirm that the new output shows the new values you assigned to the variables.

# INTRODUCING ERRORS INTO A PROGRAM

Next, you will purposely introduce errors into your C++ program so that you can become familiar with the types of warnings and error messages you will see when you accidentally make similar errors.

+   1. Open the Output1.cpp file if it is not already open on your system.
+   2. Remove the parentheses after main in the main() function header, and then compile the program. Make a note of the error message generated. For example, in Microsoft Visual Studio 2005, the message is "main" : looks like a function definition, but there is no formal parameter list; skipping apparent body". This means that, although main looks like a function, it is incomplete.
+   3. Replace the parentheses and compile the program again. All error messages are gone.
+   4. Continue to introduce each of the following errors. Compile the program, note the error, fix the error, and compile the program again. Save the document with your list of error messages and their causes as CommonCompilerErrorMessages.doc.
+   5. Change the spelling of main() to mian().
+   6. Remove the opening curly brace of the main() function.
+   7. Remove the statement that declares the creditHours variable.
+   8. Remove the statement that assigns 15 to creditHours.
+   9. Remove the preprocessor directive #include<iostream>.
+   10. Misspell cout in one of the cout statements.
+   11. Remove the last semicolon in the program.