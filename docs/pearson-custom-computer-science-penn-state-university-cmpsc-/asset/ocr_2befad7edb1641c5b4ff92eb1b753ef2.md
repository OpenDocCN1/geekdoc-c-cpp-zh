# Figure 12

![](bbox=[0.215, 0.142, 0.742, 0.278])

In the figure, newValues is shown starting at memory address 8012 and oldValues is shown starting at 8024. (Of course, these are just arbitrary addresses, picked for illustration purposes. In reality the addresses would probably be different.) Table 2 shows various expressions that use the names of these arrays, and their values.

# Table 2

| Expression | Value |
| :--- | :--- |
| oldValues[0] | 10 (Contents of Element 0 of oldValues) |
| oldValues[1] | 100 (Contents of Element 1 of oldValues) |
| oldValues[2] | 200 (Contents of Element 2 of oldValues) |
| oldValues[3] | 300 (Contents of Element 3 of oldValues) |
| newValues | 8012 (Memory Address of newValues) |
| oldValues | 8024 (Memory Address of oldValues) |

Because the name of an array without the brackets and subscript stands for the array's starting memory address, the following statement

```
newValues = oldValues;
```

is interpreted by C++ as

```
8012 = 8024;
```

The statement will not work because you cannot change the starting memory address of an array.

# Printing the Contents of an Array

Suppose we have the following array definition:

```
const int SIZE = 5;
int numbers [SIZE] = {10, 20, 30, 40, 50};
```

You now know that an array's name is seen as the array's beginning memory address. This explains why the following statement cannot be used to display the contents of array:

```
cout << numbers << endl; //Wrong!
```