+   6.1.1 What is the name of the looping control structure studied in this section? (p. 244)
+   6.1.2 What is the data type of the condition expression used in a While statement? (p. 245)
+   6.1.3 What if the condition expression used in a While statement does not have type bool? (p. 245)
+   6.1.4 An if statement is used to choose a course of action where as the While statement is used to ________ a course of action. (p. 245)

# 6.2 Phases of Loop Execution

The body of a loop is executed in several phases:

+   **Loop entry** The point at which the flow of control reaches the first statement inside a loop
+   **Iteration** An individual pass through, or repetition, of the body of a loop
+   **Loop test** The point at which the While expression is evaluated and the decision is made either to begin a new iteration or to skip the statement immediately following the loop
+   **Loop exit** The point at which the repetition of the loop body ends and control passes to the first statement following the loop
+   **Termination condition** The condition that first causes a loop to be exited.

+   - The moment that the flow of control reaches the first statement inside the loop body is the loop entry.
+   - Each time the body of a loop is executed, a pass is made through the loop. This pass is called an iteration.
+   - Before each iteration, control is transferred to the loop test at the beginning of the loop.
+   - When the last iteration is complete and the flow of control has passed to the first statement following the loop, the program has exited the loop. The condition that causes a loop to be exited is the termination condition. In the case of a While loop, the termination condition is that the While expression becomes false.

Notice that the loop exit occurs at only one point: when the loop test is performed. Even though the termination condition may become satisfied midway through the execution of the loop, the current iteration is completed before the computer checks the While expression again.

The concept of looping is fundamental to programming. In this chapter, we spend some time looking at typical kinds of loops and ways of implementing them with the While statement. These looping situations come up again and again when you are analyzing problems and designing algorithms.

+   6.2.1 What are the four phases of loop execution? (p. 246)

# 6.3 Loops Using the While Statement

+   **Count-controlled loop** A loop that executes a specified number of times.
+   **Event-controlled loop** A loop that terminates when something happens inside the loop body to signal that the loop should be exited.

In solving problems, you will come across two major types of loops: count-controlled loops, which repeat a specified number of times, and event-controlled loops, which repeat until something happens within the loop.
If you are making an angel food cake and the recipe reads, “Beat the mixture 300 strokes,” you are executing a count-controlled loop. If you are making a pie crust and the recipe reads, “Cut with a pastry blender until the mixture resembles coarse meal,” you are executing an event-controlled loop; you don’t know ahead of time the exact number of loop iterations.