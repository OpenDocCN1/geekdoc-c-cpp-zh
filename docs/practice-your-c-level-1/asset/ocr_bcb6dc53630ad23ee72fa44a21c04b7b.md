# for loop

3. Explain the components and the functioning of a for loop, using the sample code below:

```
```
int loopCounter;
for(loopCounter=3; loopCounter < 10; loopCounter++)
{
 // do action
}
```
```

The control section of a for loop consists of the following elements:

+   1. The keyword **for**, which brackets the other control elements of the loop.
+   2. The other control elements which are semi-colon separated within the brackets.

In the brackets we have, in order, the following:

+   1. A statement indicating the name of the control variable for the **for** loop, with its initial value specified. In our example above, we state that our loop counting variable named **loopCounter** has an initial value of 3. Note that the initialization of the control variable does not have to be done inside the control section of the **for** loop; in such a case, the initialization section of the **for** loop will be left blank.
+   2. A conditional statement that states the condition **which while true** permits the **for** loop to continue running. In our example we are saying “keep performing this loop **while** the value of the variable **loopCounter** is less than 10”.
+   3. Finally, an increment statement, which indicates the incremental value to add to the loop counter after each iteration of the actions that are supposed to be performed in the statements governed by the **for** loop are performed. In our example here, we indicate that the loop counter **loopCounter** should be incremented by 1.

The body of the for loop is shown in this example as:

```
```
{
 // do action
}
```
```

These braces that immediately follow the **for** loop surround the code that is to be run on each iteration of the for loop.

A **for** loop is, in a sense, a repackaged **while** loop in C#. This can be said because its conditional statement is saying “_while this condition is true_ continue looping”.

Note that if you only have one line that you want to be performed for each iteration of a **for** loop, there is no need to put braces around the single line to be run. For example we would write;

```
```
int loopCounter;
for(loopCounter=3; loopCounter < 10; loopCounter++)
single line of action.
```
```

Another point to note is that it is acceptable for any (or all) of the loop control components to be missing! Only the two semicolons in the control statement are mandatory.

4. We have the following array definition: int[] intArray01 = new int[]{18,42,26,44,55};
Using a for loop, print out the values contained in this array, in the following format:
intArray01[index] = <value>

```
```
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 int[] intArray01 = new int[]{ 18, 42, 26, 44, 55 };
 int loopCounter;
 for (loopCounter = 0; loopCounter < intArray01.Length; loopCounter = loopCounter + 1)
 {
```
```