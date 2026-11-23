Because the first roll was a 6, the very first time that the condition of the while statement was evaluated, it was false. As a result, the statements inside the body of the while loop were *not* performed, not even *once*. Rather, Processing skipped over them and moved on to the statement after the while.

```
```
int roll;
roll = int( random(1, 7) );
println("First roll: " + roll);
while (roll != 6) -> false!
{
    roll = int( random(1, 7) );
    println("Roll again: " + roll);
}
println("Game Over!");
```
```

![](bbox=[0.59, 0.2, 0.63, 0.22])

If the first roll is a 6 then the condition is already false.
Thus, the statements in the body of the loop are not performed even once.
Processing then moves on to the first statement after the while statement.

The while statement is sometimes called a *pretest* or *test-the-top* loop because the *condition* is evaluated before any of the statements in the body of the loop are executed. Thus, the statements in the *body* of a while loop will be performed *zero or more* times.

Save the RollWhile program. We will return to this program later in this chapter.

# Avoiding Infinite Loops

It is very important that the loop condition we choose is one that will eventually become *false*. This ensures that the looping action of the while statement will eventually “terminate,” that is, stop. Otherwise, if the loop condition never becomes false, then we have created what is known as an **infinite loop**. This is a programming error that, at the very least, will require us to stop the program manually. We might also need to close the Processing program.* It might even be necessary to shut down and restart the computer.

Here’s a strategy for avoiding an infinite loop. The loop condition of a while statement typically includes a *variable*. For example, the condition of our current while statement contains the *roll* variable:

```
```
while (roll != 6)
```
```

To prevent an infinite loop, there must be a statement *inside the body* of the loop that *changes* the value of this variable: