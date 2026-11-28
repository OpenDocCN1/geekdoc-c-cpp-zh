# Swapping Array Elements

As you saw in the description of the selection sort algorithm, certain elements are swapped as the algorithm steps through the array. Let's briefly discuss the process of swapping two items in computer memory. Assume we have the following variable declarations:

```
int a = 1;
int b = 9;
```

Suppose we want to swap the values in these variables so the variable a contains 9 and the variable b contains 1. At first, you might think that we need only assign the variables to each other, like this:

```
// ERROR! The following does NOT swap the variables.
a = b;
b = a;
```

To understand why this does not work, let's step through the code. The first statement is a = b. This causes the value 9 to be assigned to a. But, what happens to the value 1 that was previously stored in a? Remember, when you assign a new value to a variable, the new value replaces any value that was previously stored in the variable. So, the old value, 1, is thrown away. Then the next statement is b = a. Since the variable a contains 9, this assigns 9 to b. After these statements execute, the variables a and b both contain the value 9.

To successfully swap the contents of two variables, we need a third variable that can serve as a temporary storage location:

```
int temp;
```

Then we can perform the following steps to swap the values in the variables a and b:

+   * Assign the value of a to temp.
+   * Assign the value of b to a.
+   * Assign the value of temp to b.

Figure 7-35 shows the contents of these variables as we perform each of these steps. Notice that after the steps are finished, the values in a and b are swapped.

# Figure 7-35 Swapping the values of a and b

![](bbox=[0.253, 0.69, 0.885, 0.95])