| Loop | Output | Explanation |
| :--- | :--- | :--- |
| i = 0<br>total = 0<br>while total < 10 :<br> i = i + 1<br> total = total + i<br>print(i, total) | 1 1<br>2 3<br>3 6<br>4 10 | When total is 10, the loop condition is false, and the loop ends. |
| i = 0<br>total = 0<br>while total < 10 :<br> i = i + 1<br> total = total - 1<br>print(i, total) | 1 -1<br>2 -3<br>3 -6<br>4 -10<br>. . . | Because total never reaches 10, this is an "infinite loop" (see Common Error 4.2 on page 161). |
| i = 0<br>total = 0<br>while total < 0 :<br> i = i + 1<br> total = total - i<br>print(i, total) | (No output) | The statement total < 0 is false when the condition is first checked, and the loop is never executed. |
| i = 0<br>total = 0<br>while total >= 10 :<br> i = i + 1<br> total = total + i<br>print(i, total) | (No output) | The programmer probably thought, "Stop when the sum is at least 10." However, the loop condition controls when the loop is executed, not when it ends. (see Common Error 4.2 on page 161). |
| i = 0<br>total = 0<br>while total >= 0 :<br> i = i + 1<br> total = total + i<br>print(i, total) | (No output, program does not terminate) | Because total will always be greater than or equal to 0, the loop runs forever. It produces no output because the print function is outside the body of the loop, as indicated by the indentation. |

# ## Don't Think "Are We There Yet?"

When doing something repetitive, most of us want to know when we are done. For example, you may think, "I want to get at least $20,000," and set the loop condition to balance >= TARGET

But the while loop thinks the opposite: How long am I allowed to keep going? The correct loop condition is while balance < TARGET :

In other words: "Keep at it while the balance is less than the target."

![](bbox=[0.73, 0.73, 0.89, 0.91])

> > When writing a loop condition, don't ask, "Are we there yet?" The condition determines how long the loop will keep going.