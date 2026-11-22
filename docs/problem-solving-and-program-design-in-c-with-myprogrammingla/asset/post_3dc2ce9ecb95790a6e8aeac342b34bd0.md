
The second `for` loop accumulates (in `sum`) the sum of all values stored in the array. The loop also accumulates (in `sum_sqr`) the sum of the squares of all element values. This loop implements the formulas

```
sum = x[0] + x[1] + \cdots + x[6] + x[7] = \sum_{i=0}^{MAX_ITEM-1} x[i]
```

```
sum_sqr = x[0]^2 + x[1]^2 + \cdots + x[6]^2 + x[7]^2 = \sum_{i=0}^{MAX_ITEM-1} x[i]^2
```

This loop will be discussed in detail later.

The last `for` loop,

```
for (i = 0; i < MAX_ITEM; ++i)
    printf("%3d%4c%9.2f%c%9.2f\n", i, ' ', x[i], ' ',
           x[i] - mean);
```

displays a table. Each line of the table displays an array subscript, an array element, and the difference between that element and the mean, x[i] - mean. Notice that the placeholders in the format string of the call to `printf` cause each column of values in the output table to be lined up under its respective column heading.

Now that we have seen the entire program, we will take a closer look at the computation for loop:

```
/* Computes the sum and the sum of the squares of all data */
sum = 0;
sum_sqr = 0;
for (i = 0; i < MAX_ITEM; ++i) {
    sum += x[i];
    sum_sqr += x[i] * x[i];
}
```

This loop accumulates the sum of all eight elements of array `x` in the variable `sum`. Each time the loop body executes, the next element of array `x` is added to `sum`. Then this array element value is squared, and its square is added to the sum being accumulated in `sum_sqr`. We trace the execution of this program fragment in Table 7.3 for the first three repetitions of the loop.

The standard deviation of a set of data is a measure of the spread of the data values around the mean. A small standard deviation indicates that the data values are all relatively close to the average value. For `MAX_ITEM` data items, if we assume that `x` is an array whose lowest subscript is 0, the standard deviation is given by the formula

```
standard deviation = \sqrt{\frac{\sum_{i=0}^{MAX_ITEM-1} x[i]^2}{MAX_ITEM} - mean^2}
```

| Statement | i | x[i] | sum | sum_sqr | Effect |
|---|---|---|---|---|---|
| sum = 0; | | | 0.0 | | Initializes sum |
| sum_sqr = 0; | | | | 0.0 | Initializes sum_sqr |
| for (i = 0; i < MAX_ITEM; ++i) | 0 | 16.0 | | | Initializes i to 0 which is less than 8 |
| sum += x[i]; | | | 16.0 | | Adds x[0] to sum |
| sum_sqr += x[i] * x[i]; | | | | 256.0 | Adds 256.0 to sum_sqr |
| increment and test i | 1 | 12.0 | | | 1 < 8 is true |
| sum += x[i]; | | | 28.0 | | Adds x[1] to sum |
| sum_sqr += x[i] * x[i]; | | | | 400.0 | Adds 144.0 to sum_sqr |
| increment and test i | 2 | 6.0 | | | 2 < 8 is true |
| sum += x[i]; | | | 34.0 | | Adds x[2] to sum |
| sum_sqr += x[i] * x[i]; | | | | 436.0 | Adds 36.0 to sum_sqr |

In Fig. 7.2, this formula is implemented by the statement
st_dev = sqrt(sum_sqr / MAX_ITEM - mean * mean);

### Program Style Using Loop Control Variables as Array Subscripts

In Fig. 7.2, the variable i, which is the counter of each indexed for loop, determines which array element is manipulated during each loop repetition. The use of the loop control variable as an array subscript is common, because it allows the programmer to specify easily the sequence in which the elements of an array are to be manipulated. Each time the value of the loop control variable is increased, the next array element is automatically selected. Note that the same loop control variable is used in all three loops. This reuse is not necessary, but is permitted since the loop control variable is always initialized at loop entry. Thus, i is reset to 0 when each loop is entered.

## EXERCISES FOR SECTION 7.3

### Self-Check

- 1. Write an indexed for loop to fill the arrays described in Exercise 3 at the end of Section 7.1. Each array element should be assigned the value specified for it.

### Programming

- 1. Write an indexed `for` loop to fill an array `prime` such that element `prime[0]` contains the first prime number, `prime[1]` the second prime number, and so on. The prime numbers will be provided as data. Also, write a loop that calculates the sum of all the prime numbers stored.

## 7.4 Using Array Elements as Function Arguments

Figure 7.2 uses `x[i]` as an arguments for functions `scanf` and `printf`. The actual array element referenced depends on the value of `i`. The call

```
printf("%3d%4c%9.2f%5c%9.2f\n", i, ' ', x[i], ' ', x[i] - mean);
```

uses array element `x[i]` as an input argument to function `printf`. When `i` is 3, the value of `x[3]` or `8.0` is passed to `printf` and displayed.

The call

```
scanf("%lf", &x[i]);
```

uses array element `x[i]` as an output argument of `scanf`. When `i` is 4, a pointer to array element `x[4]` is passed to `scanf`, and `scanf` stores the next value scanned (`2.5`) in element `x[4]`.

You can also pass array elements as arguments to functions that you write. Each array element must correspond to a formal parameter that is the same simple type as the array element.

### EXAMPLE 7.6

The function prototype below shows one type `double` input parameter (`arg_1`) and two type `double *` output parameters (`arg_2_p` and `arg_3_p`).

```
void do_it (double arg_1, double *arg_2_p, double *arg_3_p);
```

If `p`, `q`, and `r` are declared as type `double` variables in the calling module, the statement

```
do_it (p, &q, &r);
```

passes the value of `p` to function `do_it` and returns the function results to variables `q` and `r`. If `x` is declared as an array of type `double` elements in the calling module, the statement

```
do_it(x[0], &x[1], &x[2]);
```

uses the first three elements of array `x` as actual arguments. Array element `x[0]` is an input argument and `x[1]` and `x[2]` are output arguments (see Fig. 7.3). In function `do_it`, you can use statements like

```
*arg_2_p = ...\n*arg_3_p = ...
```

### FIGURE 7.3 Data Area for Calling Module and Function do_it

![](img/944e01ebbdc28f505e9d5f582696b394_409_0.png)

to return values to the calling module. These statements use indirection to follow the pointers arg2_p and arg3_p to send the function results back to the calling module. Because the function parameters arg2_p and arg3_p contain addresses of array elements x[1] and x[2], the function execution changes the values of those elements.

## EXERCISES FOR SECTION 7.4

### Self-Check

- 1. Write a statement that assigns to seg_len the length of a line segment from x_i y_i to x_i+1,y_i+1 using the formula

\(\sqrt{(x_{i+1} - x_i)^2 + (y_{i+1} - y_i)^2}\)

Assume that x_i represents the ith element of array x, y_i represents the ith element of array y, and the minimum i is 0.

- 2. Write a for loop that sums the odd values from the LIST_SIZE element array list. For example, the sum for this list would be 113 (51 + 17 + 45).

| list[0] | list[1] | list[2] | list[3] | list[4] | list[5] |
|---|---|---|---|---|---|
| 30 | 12 | 51 | 17 | 45 | 62 |

- 3. Write a for loop that sums the even-numbered elements (elements 0, 2, and 4) from array list. For the list shown in Exercise 2, the sum would be 126 (30 + 51 + 45).

### Programming

- 1. Write a program to store an input list of ten integers in an array; then display a table similar to the following, showing each data value and what percentage each value is of the total of all ten values.

| n | percent of total |
|---|---|
| 8 | 4.00 |
| 12 | 6.00 |
| 18 | 9.00 |
| 25 | 12.50 |
| 24 | 12.00 |
| 30 | 15.00 |
| 28 | 14.00 |
| 22 | 11.00 |
| 23 | 11.50 |
| 10 | 5.00 |

## 7.5 Array Arguments

Besides passing individual array elements to functions, we can write functions that have arrays as arguments. Such functions can manipulate some, or all, of the elements corresponding to an actual array argument.

### Formal Array Parameters

We have seen that an array name with no subscript is a pointer, so when an array name with no subscript appears in the argument list of a function call, what is actually stored in the function's corresponding formal parameter is the address of the initial array element. In the function body, we can use subscripts with the formal parameter to access the array's elements. However, the function manipulates the original array, not its own personal copy, so an assignment to one of the array elements by a statement in the function changes the contents of the original array.

### EXAMPLE 7.7

Figure 7.4 shows a function that stores the same value (in_value) in all elements of the array corresponding to its formal array parameter list. The statement list[i] = in_value; stores in_value in element i of its actual array argument.
