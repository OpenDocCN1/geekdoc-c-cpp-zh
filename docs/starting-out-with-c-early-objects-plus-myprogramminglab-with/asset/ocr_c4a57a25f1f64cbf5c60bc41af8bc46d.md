# Program 5-1 (continued)

```
int number = 1;

while (number <= 5)
{
    cout << "Hello ";
    number = number + 1;
}

cout << "\nThat's all!\n";
return 0;
}
```

# Program Output

```
Hello Hello Hello Hello Hello
That's all!
```

Let's take a closer look at this program. In line 7 an integer variable number is defined and initialized with the value 1. In line 9 the while loop begins with this statement:

```
while (number <= 5)
```

This statement tests the variable number to determine whether its value is less than or equal to 5. Because it is, the statements in the body of the loop (lines 11 and 12) are executed:

```
cout << "Hello ";
number = number + 1;
```

The statement in line 11 prints the word “Hello.” The statement in line 12 adds one to number, giving it the value 2. This is the last statement in the body of the loop, so after it executes the loop starts over. It tests the expression number <= 5 again, and because it is still true, the statements in the body of the loop are executed again. This cycle repeats until the value of number equals 6, making the expression number <= 5 false. Then the loop is exited. This is illustrated in Figure 5-2.

# Figure 5-2

![](bbox=[0.25, 0.685, 0.75, 0.85])

Each execution of a loop is known as an iteration. This loop will perform five iterations before the expression number <= 5 is tested and found to be false, causing the loop to terminate. The program then resumes execution at the statement immediately following the loop. A variable that controls the number of time a loop iterates is