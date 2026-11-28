```
Program 5-1 (continued)
5 int main()
6 {
7     int count = 1;
8
9     while (count <= 5)
10    {
11        cout << "Hello ";
12        count = count + 1;
13    }
14    cout << "\nThat's all!\n";
15    return 0;
16 }
```

```
Program count
Hello Hello Hello Hello Hello
That's all!
```

Let’s take a closer look at this program. In line 7 an integer variable count is defined and initialized with the value 1. In line 9 the while loop begins with this statement:

```
while (count <= 5)
```

This statement tests the variable count to determine whether its value is less than or equal to 5. Because it is, the statements in the body of the loop (lines 11 and 12) are executed:

```
cout << "Hello ";
count = count + 1;
```

The statement in line 11 prints the word “Hello”. The statement in line 12 adds one to count, giving it the value 2. This is the last statement in the body of the loop, so after it executes the loop starts over. It tests the expression count <= 5 again, and because it is still true, the statements in the body of the loop are executed again. This cycle repeats until the value of count equals 6, making the expression count <= 5 false. Then the loop is exited. This is illustrated in Figure 5-2.

# Figure 5-2

![](bbox=[0.22, 0.7, 0.75, 0.88])