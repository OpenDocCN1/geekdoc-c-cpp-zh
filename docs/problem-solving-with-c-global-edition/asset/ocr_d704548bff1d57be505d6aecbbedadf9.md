34. What is the output of the following (when embedded in a complete program)?

```
int n = 5;
while (--n > 0)
{
    if (n == 2)
    exit(0);
    cout << n << " ";
}
cout << "End of Loop.";
```

35. What does a break statement do? Where is it legal to put a break statement?

# 3.4 DESIGNING LOOPS

> > Round and round she goes, and where she stops nobody knows.
> > TRADITIONAL CARNIVAL BARKER'S CALL

When designing a loop, you need to design three things:

+   1. The body of the loop
+   2. The initializing statements
+   3. The conditions for ending the loop

We begin with a section on two common loop tasks and show how to design these three elements for each of the two tasks.

# Loops for Sums and Products

Many common tasks involve reading in a list of numbers and computing their sum. If you know how many numbers there will be, such a task can easily be accomplished by the following pseudocode. The value of the variable this_many is the number of numbers to be added. The sum is accumulated in the variable sum.

```
sum = 0;
repeat the following this_many times:
    cin >> next;
    sum = sum + next;
end of loop.
```

This pseudocode is easily implemented as the following for loop:

```
int sum = 0;
for (int count = 1; count <= this_many; count++)
```