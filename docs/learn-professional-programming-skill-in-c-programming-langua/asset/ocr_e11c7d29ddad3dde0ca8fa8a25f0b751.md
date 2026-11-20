# The Nested Loops

When we use one loop inside in the body of another loop then it is called nested loop and this process is called nesting of loops. In a nested loop the first loop is called outer loop and the second loop which we use inside in the body of another loop is called inner loop. The outer loop is also called driver loop or main loop because it repeats the inner loop again and again until the condition of the outer loop becomes false. The outer loop repeats the inner loop because the inner loop is always in the body of the outer loop and all loops always repeats their bodies. Therefore, in case of nested loop the inner loop is body of the outer loop. In a nested loop each iteration of the outer loop executes the inner loop completely. When outer loop starts its first iteration then inner loop iterates or executes completely similarly, when outer loop starts its second iteration then the inner loop again iterates or executes completely and when outer loop starts its third iteration then the inner loop again iterates and executes completely for the third time and this process continues until the condition of the outer loop becomes false. When the condition of the outer loop becomes false then the whole nested loop becomes false and terminates iteration.

Moreover, we can also nest more than two loops. In case of more than two loops the first loop is called outer most loop and when the first loop or outer most loop becomes false then the entire loops will be false. We can nest all types of loops for example, nested for loops, nested while loops, and nested do-while loops. Following is the general syntax of nested loops:

```
Loop1
{
Loop2
{
Loop3
{
...............
...............
Loop-n
```