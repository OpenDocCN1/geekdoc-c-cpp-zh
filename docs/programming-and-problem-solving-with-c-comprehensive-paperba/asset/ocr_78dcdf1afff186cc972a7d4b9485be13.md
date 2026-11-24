# Count-Controlled Loops

A count-controlled loop uses a variable we call the _loop control variable_ in the loop test. Before we enter a count-controlled loop, we have to _initialize_ (set the initial value of) the loop control variable and then test it. Then, as part of each iteration of the loop, we must _increment_ (increase by 1) the loop control variable. Here's an example in a program that repeatedly outputs “Hello!” on the screen:

```
// *******************************************************
// This program demonstrates a count-controlled loop
// *******************************************************
#include <iostream>
using namespace std;
int main()
{
   int loopCount;      // Loop control variable
   loopCount = 1;      // Initialization
   while (loopCount <= 10)  // Test
   {
      cout << "Hello!" << endl;
      loopCount = loopCount + 1;  // Incrementation
   }
   return 0;
}
```

In the Hello program, loopCount is the loop control variable. It is set to 1 before loop entry. The While statement tests the expression

```
LoopCount <= 10
```

and executes the loop body as long as the expression is true. Inside the loop body, the main action we want to be repeated is the output statement. The last statement in the loop body increments loopCount by adding 1 to it.

Notice the form of the statement in which we increment the loop control variable:

```
variable = variable + 1;
```

This statement adds 1 to the current value of the variable, and the result replaces the old value. Variables that are used this way are called counters. In the Hello program, loopCount is incremented with each iteration of the loop—we use it to count the iterations. The loop control variable of a count-controlled loop is always a counter.

Of course, we've encountered another way of incrementing a variable in C++. The incrementation operator (++) increments the variable that is its operand. The statement

```
loopCount++;
```

has precisely the same effect as the assignment statement

```
loopCount = loopCount + 1;
```