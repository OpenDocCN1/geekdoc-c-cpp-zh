Some programmers use break and continue statements to leave a loop. A break statement exits the nearest enclosing switch, while, do, for, or foreach statement. A continue statement starts a new iteration of the loop contained in the nearest enclosing while, do, for, or foreach statement. Collectively, break and continue are jump statements, because they cause program logic to “jump” out of the normal flow of control in a logical structure. Using jump statements (except in a switch structure) almost always makes your programs more confusing, and their use is not recommended. However, you might see jump statements in programs written by others.

# Improving Loop Performance

+   1. You can improve loop performance by making sure the loop does not include unnecessary operations or statements.
+   2. You can improve loop performance by declaring temporary variables outside of a loop instead of continuously redeclaring them.
+   3. You can improve loop performance by omitting the initialization of the loop control variable.

The false statement is #3. A loop control variable must be initialized for every loop.

# Looping Issues in GUI Programs

Using a loop within a method in a GUI application is no different from using one in a console application; you can use while, for, and do ...while statements in the same ways in both types of programs. For example, Figure 5-18 shows a GUI Form that prompts a user to enter a number and then displays “Hello” the corresponding number of times. The image on the left shows the Form when the program starts, and the image on the right shows the output after the user enters a value and clicks the button. Figure 5-19 shows the code in the greetingsButton_Click() method. When a user clicks the greetingsButton, an integer is extracted from the TextBox on the Form. Then a for loop appends “Hello” and a newline character to the Text property of the outputLabel the correct number of times.