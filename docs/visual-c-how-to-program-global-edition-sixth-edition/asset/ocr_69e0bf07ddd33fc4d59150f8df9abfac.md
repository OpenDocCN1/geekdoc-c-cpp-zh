types (as discussed in Section 7.6.1). If we assume that variable a is 5 and variable b is 6, then the statement

```
c[a + b] += 2;
```

evaluates the expression a + b to determine the index and in this case adds 2 to element c[11]. Array-access expressions can be used on the left side of an assignment to place a new value into an array element.

# Examining Array c in More Detail

Let's examine array c in Fig. 8.1 more closely. The name of the variable that references the array is c. Every array instance knows its own length and provides access to this information with the Length property. For example, the expression c.Length returns array c's length (that is, 12). The Length property of an array is read only, so it cannot be changed. The array's 12 elements are referred to as c[0], c[1], c[2], ..., c[11]. Referring to elements outside of this range, such as c[-1] or c[12], is a runtime error (as we'll demonstrate in Fig. 8.9). The value of c[0] is -45, the value of c[1] is 6, the value of c[2] is 0, the value of c[7] is 62 and the value of c[11] is 78. To calculate the sum of the values contained in the first three elements of array c and store the result in variable sum, we'd write

```
sum = c[0] + c[1] + c[2];
```

To divide the value of c[6] by 2 and assign the result to the variable x, we'd write

```
x = c[6] / 2;
```

# 8.3 Declaring and Creating Arrays

Arrays occupy space in memory. Since they're objects, they're typically created with keyword new. To create an array object, you specify the type and the number of array elements in an array-creation expression that uses keyword new and returns a reference that can be stored in an array variable. The following statement creates an array object containing 12 int elements—each initialized to 0 by default—and stores the array's reference in variable c:

```
int[] c = new int[12];
```

When you create an array with new, each element of the array receives the default value for the array's element type—0 for the numeric simple-type elements, false for bool elements and null for references. The preceding statement creates the memory for the array in Fig. 8.1 but does not populate the array with the values shown in that figure. In Section 8.4.2, we'll provide specific, nondefault initial values when we create an array.

![](bbox=[0.14, 0.81, 0.86, 0.88])

1. Section 8.4.2 shows a case in which new is not required.