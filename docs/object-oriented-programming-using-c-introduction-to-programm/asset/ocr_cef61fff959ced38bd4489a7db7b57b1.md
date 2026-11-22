# CHAPTER SUMMARY

In a while loop, a Boolean expression is evaluated. If it is false, the loop is over and program execution continues with the statement that follows the while statement. If the Boolean expression in the while statement is true, the resulting action, called the loop body (which can be a single statement or a block of statements) executes, and the Boolean expression is tested again. The cycle of execute-test-execute-test continues as long as the Boolean expression continues to be evaluated as true.

A loop control variable is a variable that controls the execution of a loop body. When you write a loop, the loop control variable should be used three times: the loop control variable must be initialized, compared to another value, and altered.

You use a loop any time you want to repeat actions. One common situation where a loop is useful is in an interactive program, when you want to force the user to enter specific values so you are assured the values are valid before proceeding with the rest of the program. Another very common situation is one where the user should enter hundreds or thousands of similar records for processing.

It is easy to make several types of mistakes with loops: adding an unwanted semicolon, forgetting curly braces, failing to initialize a loop control variable, failing to alter a loop control variable, and making the same types of mistakes you can make with selections, including forgetting that C++ is case sensitive, assuming indentation has a logical purpose, using = instead of ==, and using the AND operator when you intended to use the OR operator.

Totals are accumulated, that is, gathered together and added into a final sum, by processing individual records one at a time in a loop.

The for statement or for loop can be used as an alternative to the while statement. It is frequently used in a definite loop, or a loop that must execute a definite number of times, but it can be used to replace any while loop inside the parentheses of the for statement; semicolons separate three expressions—initialize, evaluate, and alter.

Whether you use a while loop or a for loop, the loop body might never execute. Both of these loops are pretest loops—loops in which the loop control variable is tested before the loop body is executed. When you want to ensure that a loop body executes at least once, you can use a posttest loop—one in which the loop control variable is tested after the loop body executes. In C++, the do-while statement controls a loop that tests the loop-continuing condition at the end, or bottom, of the loop.

You can place any statements you need within a loop body. When you place another loop within a loop, the loops are nested loops. You can nest any type of loop (while, for or do-while) within any other type.

You can use any structure field in a loop in the same way you would use its stand-alone counterpart.