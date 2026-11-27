Two operations are happening in this if statement: (1) The value in x is tested to determine if it is greater than 10, and (2) x is incremented. Because the increment operator is used in postfix mode, the comparison happens first. Since 10 is not greater than 10, the cout statement won't execute. If the mode of the increment operator is changed, however, the if statement will compare 11 to 10 and the cout statement will execute:

```
x = 10;
if (++x > 10)
    cout << "x is greater than 10.\n";
```

# Checkpoint

mypprogramminglab www.myprogramminglab.com

# 5.1 What will the following program segments display?

+   A)
+   x = 2;
+   y = x++;
+   cout << x << y;
+   
+   B)
+   x = 2;
+   y = ++x;
+   cout << x << y;
+   
+   C)
+   x = 2;
+   y = 4;
+   cout << x++ << --y;
+   
+   D)
+   x = 2;
+   y = 2 * x++;
+   cout << x << y;
+   
+   E)
+   x = 99;
+   if (x++ < 100)
+       cout << "It is true!\n";
+   else
+       cout << "It is false!\n";
+   
+   F)
+   x = 0;
+   if (++x)
+       cout << "It is true!\n";
+   else
+       cout << "It is false!\n";

# 5.2 Introduction to Loops: The while Loop

CONCEPT: A loop is part of a program that repeats.

Chapter 4 introduced the concept of control structures, which direct the flow of a program. A loop is a control structure that causes a statement or group of statements to repeat. C++ has three looping control structures: the while loop, the do-while loop, and the for loop. The difference between these structures is how they control the repetition.

VideoNote The while Loop