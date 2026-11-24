Output
Enter number of students and subjects
3 6
Enter roll_number : 8701
Enter marks of 6 subjects for ROLL NO 8701
81 75 83 45 61 59
TOTAL MARKS = 404 ( First Division )
Enter roll_number : 8702
Enter marks of 6 subjects for ROLL NO 8702
51 49 55 47 65 41
TOTAL MARKS = 308 ( Second Division )
Enter roll_number : 8704
Enter marks of 6 subjects for ROLL NO 8704
40 39 31 47 39 25
TOTAL MARKS = 201 ( *** F.A.I.L *** )

# Fig. 6.5 Illustration of nested for loops

# Selecting a loop

+   Given a problem, the programmer's first concern is to decide the type of loop structure to be used. To choose one of the three loop supported by C, we may use the following strategy:
+   • Analyse the problem and see whether it required a pre-test or post-test loop.
+   • If it requires a post-test loop, then we can use only one loop, do-while.
+   • If it requires a pre-test loop, then we have two choices: for and while.
+   • Decide whether the loop termination requires counter-based control or sentinel-based control.
+   • Use for loop if the counter-based control is necessary.
+   • Use while loop if the sentinel-based control is required.
+   • Note that both the counter-controlled and sentinel-controlled loops can be implemented by all the three control structures.

# 6.5 JUMPS IN LOOPS

Loops perform a set of operations repeatedly until the control variable fails to satisfy the test-condition. The number of times a loop is repeated is decided in advance and the test-condition is written to achieve this. Sometimes, when executing a loop it becomes desirable to skip a part of the loop or to leave the loop as soon as a certain condition occurs. For example, consider the case of searching for a particular name in a list containing, say, 100 names. A program loop written for reading and testing the names 100 times must be term

nated as soon as the desired number is found. C permits a jump from one statement to another within a loop as well as a jump out of a loop.

# Jumping Out of a Loop

An early exit from a loop can be accomplished by using the break statement or the goto statement. We have already seen the use of the break in the switch statement and the goto in the if...else construct. These statements can also be used within while, do, or for loops. They are illustrated in Fig. 6.6 and Fig. 6.7.
When a break statement is encountered inside a loop, the loop is immediately exited and the program continues with the statement immediately following the loop. When the loops are nested, the break would only exit from the loop containing it. That is, the break will exit only a single loop.
Since a goto statement can transfer the control to any place in a program, it is useful to provide branching within a loop. Another important use of goto is to exit from deeply nested loops when an error occurs. A simple break statement would not work here.

![](bbox=[0.51, 0.36, 0.93, 0.83])

# Fig. 6.6 Exiting a loop with break statement