```
double x[] = {1.2, 3.5, 2.7};
```

In the latter case, the compiler computes the length of the array based on the number of elements included between curly brackets [ ]. We can also implicitly fill an array by declaring it as follows:

```
double x[3] = {1:0};
```

In this example, x[0] is set equal to 1.0 and the other two elements of x are automatically set to zero. Thus, an array can easily be reset with the declaration

```
int k[100] = {0};
```

Finally, we can use a cycle to fill an array.

```
#define LEN 100
int k[LEN];
for (j = 0; j < LEN; ++j) {
    k[j] = j + 1;
}
```

In this example, the array k is filled with consecutive integer numbers starting from 1 up to 100.

The array indexes used in statements may be constants or integer variables or expressions. This results in large flexibility when operating on arrays, as shown in Section 5.2.

# 5.2 Algorithms with arrays

In this section we examine some logical operations on arrays. We will see how to use and manipulate these type of data structures. At the same time, though, it introduces some generic problems which are fully developed in Chapter 16. For simplicity, we consider arrays of integers. Still, all of the following observations can be extended to float or double numbers or any other derived type.

As a first example, we consider the problem of computing the minimum, the maximum and the average of a list of numbers entered, for instance, from the keyboard (this example becomes more interesting when applied to numbers read from a file or generated in a random way).

The program of Listing 5.1 solves this problem. It fills the array data with N integer numbers read from the keyboard (lines 10-13). To identify the minimum and maximum, each element is examined in the for cycle on