# Program 6-3 (continued)

```
29 /**********************************************************************
30 * second *
31 * This function displays a message. *
32 ***********************************************************************/
33 void second()
34 {
35 cout << "I am now inside the function second.\n";
36 }
```

# Program Output

I am starting in function main.
I am now inside the function first.
I am now inside the function second.
Now I am back in function main again.

In lines 15 and 16 of Program 6-3, function main contains a call to first and a call to second:

```
first();
second();
```

Each call statement causes the program to branch to a function and then back to main when the function is finished. Figure 6-4 illustrates the paths taken by the program.

# Figure 6-4

![](bbox=[0.23, 0.555, 0.77, 0.88])