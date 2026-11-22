The use of the `break` statement is probably the trickiest part of using the `switch` statement—especially if you are familiar with a language such as Visual Basic, which does not require such a construct. It’s important to add the `break` statement to the end of each case, or the program flow simply “falls through” to the next possible value, even if that value would not otherwise evaluate to true. As a beginner, you should always place the `break` statement at the end of each case.

The last case, which works just like the `else` clause of the multi-value `if` statement, is called `default`. It defines code to execute if none of the other cases are active; it’s smart to test for a `default` case even if you think it is impossible for the computer to get to this default option. Crazy things happen. It’s good to be prepared for them.

# COMBINING A FORM AND ITS RESULTS

Most of your PHP programs up to now have had two distinct files. An HTML file has a form, which calls a PHP program. It can be tedious to keep track of two separate files. Use the `if` statement to combine both functions into one page.

The Hi User program shown in Figures 3.10 and 3.11 looks much like its counterpart in Chapter 2, “Using Variables and Input,” but it has an important difference. Rather than being an HTML page and a separate PHP program, the entire program resides in one file on the server.

![](bbox=[0.14, 0.59, 0.74, 0.94])

FIGURE 3.10
The HTML page is actually produced through the “Hi User” PHP code.