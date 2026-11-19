
pointer (such as arr and the return location) occupies 8 bytes. To make the frames easier to read, each starts at an address that is a multiple of 100.

| Frame | Symbol | Address | Value | Symbol | Address | Value |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| partition | val | 224 | garbage | arr[3] | 10012 | garbage |
| | left | 220 | 4 | arr[2] | 10008 | garbage |
| | ind | 216 | 0 | arr[1] | 10004 | garbage |
| | arr | 208 | A10000 | arr[0] | 10000 | garbage |
| | RL | 200 | RL2 | | | |
| main | arr | 104 | A10000 | | | |
| | n | 100 | 4 | | | |
| Stack Memory | Heap Memory | | | | | |

| Frame | Symbol | Address | Value | Symbol | Address | Value |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| partition | val | 224 | 1 | arr[3] | 10012 | garbage |
| | left | 220 | 4 | arr[2] | 10008 | garbage |
| | ind | 216 | 0 | arr[1] | 10004 | garbage |
| | arr | 208 | A10000 | arr[0] | 10000 | -> 1 |
| | RL | 200 | RL2 | | | |
| main | arr | 104 | A10000 | | | |
| | n | 100 | 4 | | | |
| Stack Memory | Heap Memory | | | | | |

Suppose the value of n is 4. The value of left is not zero and the terminating condition at line 15 is false. The function continues to the for loop at lines 20-25. In this for loop, val iterates from 1 to left. The value of val starts at 1. Thus line 22 first assigns 1 to arr[0]. Table 15.2 shows the call stack and the heap memory after finishing line 22. The function then calls itself at line 23. Please notice the values of ind and left. The index has changed from 0 to 1 because line 23 uses ind + 1. This is the next position in arr for the next value. In the recursive call, the function needs to partition 3 because left - val is 3. Please pay attention to the top frame of the call stack. Table 15.3 shows two frames of partition. One is called by main (please notice the return location RL2). The other is called by partition (please notice the return location RL1).

The value of left decreases in each call and eventually reaches 0. The terminating condition at line 15 is true. This means that we have reached the base case. Line 17 calls printPartition and prints the 4 elements in the array. Four elements are printed because ind is 4. Remember, ind gives the next position in the array. Four elements are printed because ind also gives the length of the partition so far. Therefore, we can pass ind as the length of the array to printPartition. The program now prints:

```
1 + 1 + 1 + 1
```

The function then returns because of line 18. After meeting the terminating condition, the top frame of the call stack is popped, and the program continues at RL1.

For the next iteration, val increments to two, as shown in Table 15.4. This violates the condition val <= left and the for loop exits. Since the function has nothing else to do after the for loop, the top frame is popped. The program now continues at line 23.

TABLE 15.3: Line 23 calls partition itself. The second and third arguments (ind and left) have changed.

| Frame | Symbol | Address | Value | Symbol | Address | Value |
|---|---|---|---|---|---|---|
| | val | 324 | garbage | | | |
| | left | 320 | → 3 | | | |
| partition | ind | 316 | → 1 | | | |
| | arr | 308 | A10000 | | | |
| | RL | 300 | RL1 | | | |
| | val | 224 | 1 | | | |
| | left | 220 | 1 | arr[3] | 10012 | garbage |
| partition | ind | 216 | 4 | arr[2] | 10008 | garbage |
| | arr | 208 | A10000 | arr[1] | 10004 | garbage |
| | RL | 200 | RL2 | arr[0] | 10000 | 1 |
| main | arr | 104 | 10000 | | | |
| | n | 100 | 4 | | | |

Stack Memory.

The for loop enters the next iteration: val becomes 2 and the condition val <= left is satisfied. Line 22 assigns 2 to arr[2] and line 23 calls the function itself again. Because left is zero, the terminating condition at line 15 is true. The program prints the first 3 elements (because ind is 3) in arr. The program prints:

```
1 + 1 + 2
```

Line 18 returns and the top frame is popped. The next iteration increments val to 3 but the condition val <= left is not satisfied. The function exits the for loop. Since the function has nothing else to do after the for loop, the function returns and the top frame is popped. For the next iteration, val becomes 2 and assigns 2 to arr[1].

Please follow the changes in the stack and heap memory closely and ensure that you fully understand. Our experience suggests that some people do not understand recursion because they do not understand how recursion modifies memory.

## 15.3 Trace Recursive Function Calls

One way to understand a program is to draw its call tree. A call tree is a graphical representation of the relationship between function calls. Figure 14.1 (b) already shows an example of a call tree. This tree is drawn “inverted” with the root at the top, and the leaves at the bottom. Consider the following example; Figure 15.1(a) illustrates the calling relation of the two functions.

![](img/53ef1200f60fbd6d474acc5e9724d107_200_0.png)

TABLE 15.4: After printing 1 + 1 + 1 + 1, the top frame is popped. Each element in the array (in heap memory) stores 1.

| Frame | Symbol | Address | Value | Symbol | Address | Value |
|---|---|---|---|---|---|---|
| partition | val | 524 | → 2 | | | |
| | left | 520 | 1 | | | |
| | ind | 516 | 3 | | | |
| | arr | 508 | A10000 | | | |
| | RL | 500 | RL1 | | | |
| partition | val | 424 | 1 | | | |
| | left | 420 | 1 | | | |
| | ind | 416 | 2 | | | |
| | arr | 408 | A10000 | | | |
| | RL | 400 | RL1 | | | |
| partition | val | 324 | 1 | | | |
| | left | 320 | 3 | | | |
| | ind | 316 | 1 | | | |
| | arr | 308 | A10000 | | | |
| | RL | 300 | RL1 | | | |
| partition | val | 224 | 1 | arr[3] | 10012 | 1 |
| | left | 220 | 4 | arr[2] | 10008 | 1 |
| | ind | 216 | 0 | arr[1] | 10004 | 1 |
| | arr | 208 | A10000 | arr[0] | 10000 | 1 |
| | RL | 200 | RL2 | | | |
| main | arr | 104 | 10000 | | | |
| | n | 100 | 4 | | | |

Stack Memory.

```
void f1()
{
f2();
}
```

Figure 15.1 (b) shows the calling relations:

```
void f1()
{
f2();
f3();
}
```

The third example is shown in Figure 15.1(c).

```
1 void f1()
2 {
3 f2();
4 f3();
5 }
6 void f2()
7 {
8 f3();
9 }
```

Figure 15.1 (d) adds a for loop to the function f1.

```
void f1()
{
    int count;
    for (count = 1; count < 4; count ++)
    {
        f2();
    }
    f3();
}
void f2()
{
    f3();
}
```

Next, let's consider the partition function:

```
void partition(int * arr, int ind, int left)
{
    int val;
    if (left == 0)
    {
        printPartition(arr, ind);
        return; // not necessary
    }
    for (val = 1; val <= left; val ++) // start at 1, not 0
    {
        arr[ind] = val;
        partition(arr, ind + 1, left - val);
    } // RL1 (return location 1)
}
```

When left is 3, then val can be 1, 2, or 3.

- 1. When val is 1, left - val is 2. Thus, partition(arr, 1, 2) is called.
- 2. When val is 2, left - val is 1. Thus, partition(arr, 1, 1) is called.
- 3. When val is 3, left - val is 0. Thus, partition(arr, 1, 0) is called.

When left is 2, val can be 1 or 2. The calling relationship is illustrated in Figure 15.2.

The call tree is a different way to help understanding the calling relation. It is a higher-level representation than the call stack because each call is represented by arguments and we do not need to examine all of the addresses and values used in each call.

## 15.4 Generate Partitions with Restrictions

The program at the beginning of this chapter prints all possible partitions. This section explains how to change the program such that it generates partitions with restrictions, for

![](img/53ef1200f60fbd6d474acc5e9724d107_203_0.png)

FIGURE 15.2: Graphical illustration of partition when the value of left starts at 3.

example, partitioning with odd numbers or using sequences of increasing numbers. One simple solution is to check whether the restrictions have been satisfied before printing. Before printing anything, the function checks whether this partition is valid satisfying the restriction. For example, if we are partitioning with odd numbers only, printPartition can be modified as follows:

```
void printPartition(int * arr, int length)
{
    // if an even number is used, do not print anything
    int ind;
    for (ind = 0; ind < length; ind ++)
    {
        if ((arr[ind] % 2) == 0) // even number is used
        {
            return;
        }
    }
    for (ind = 0; ind < length - 1; ind ++)
    {
        printf("%d + ", arr[ind]);
    }
    printf("%d\n", arr[length - 1]);
}
```

If the number to be partitioned is large, the method may generate a sequence like 2 + 1 + 1 ... and discard the sequence before it is printed. To check whether the numbers form an increasing sequence:

```
void printPartition(int * arr, int length)
{
    int ind;
    for (ind = 0; ind < length - 1; ind ++)
    {
        if (arr[ind] >= arr[ind + 1]) // not increasing
        {
            return;
        }
    }
}
