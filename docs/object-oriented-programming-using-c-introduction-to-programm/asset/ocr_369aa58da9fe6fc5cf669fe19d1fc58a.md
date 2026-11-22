![](bbox=[0.03, 0.11, 0.44, 0.22])

Figure B-4 Output of FirstProgram

+   9. If your program did not produce the output shown in Figure B-4, then you must examine the code for syntax errors. Make sure your program exactly matches the program in step 6, including all capitalization and punctuation, and try selecting Debug and Start Without Debugging again. Even if your program did execute, purposely introduce an error by removing the semicolon at the end of the cout statement. Then choose Build and Compile again.

+   10. Examine the Output pane at the bottom of the window, as shown in Figure B-5. The error message indicates the location of the file containing the error, and, in parentheses, the line number where the error was detected. An error number appears, followed by “syntax error” and a brief description of the error—in this case, “missing ;” before ’}’. When you double-click the error message, the insertion point in the editor pane is repositioned to the approximate location of the error. In this example, the insertion point moves to the line containing the closing curly brace for the program. Even though the actual error is the missing semicolon in the previous line, the compiler does not “miss” the semicolon until the closing curly brace is encountered. Frequently, a C++ error will be discovered close to, but not in the exact location where you need to make a correction.

![](bbox=[0.03, 0.6, 0.6, 0.74])

Figure B-5 Build error message

> Note that one mistake can generate many error messages. Correct the errors in order, as one correction may eliminate several error messages. Note also that the error messages will not always be helpful and the compiler will not always be able to correctly identify the cause of the error. The Help system will sometimes provide additional insight into the problem. Move the insertion point on the line with the error message and press F1 to get context-sensitive help.

+   11. Retype the missing semicolon at the end of the cout statement, and choose Debug and then Start Without Debugging again. This time the program executes successfully.