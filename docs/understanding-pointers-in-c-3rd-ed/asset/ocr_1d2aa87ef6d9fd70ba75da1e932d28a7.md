Now ptr[i] is nothing but *(ptr + i). Since ptr contains the base address of the array, *(ptr + i) would give the address of the i^th integer from the base address. Since i is going to vary from 0 to 4, this would give addresses of 0^th, 1^st, 2^nd, 3^rd and 4^th integers from the base address of the array. Naturally, the expression *(ptr + i) would give values at these addresses. Thus, the for loop would print out all the array elements.

```
```c
(17) main()
{
    int arr[] = { 0, 1, 2, 3, 4 };
    int i, *p;
    for (p = arr, i = 0; p + i <= arr + 4; p++, i++)
        printf( "%d", *(p + i) );
}
```
```

Output

0 2 4

Explanation

The following figure would help in understanding the program.

| arr[0] | arr[1] | arr[2] | arr[3] | arr[4] |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 1 | 2 | 3 | 4 |
| 6004 | 6006 | 6008 | 6010 | 6012 |

Figure 2.13

In the for loop there are multiple initialisations and multiple increments, each separated by the comma operator. In

the initialisation part, p is initialised to the base address of the array, whereas i is initialised to 0. After these initialisations the control reaches the condition. The condition is a little complicated so let us isolate it for a clearer understanding.

```
p + i <= arr + 4
```

Here + enjoys a higher priority than <=. Therefore, first p + i and arr + 4 are performed and then the <= goes to work. p + i yields 6004, whereas arr + 4 evaluates to 6012. Since 6004 is less than 6012, the condition is satisfied and the control reaches printf(), where value at ( *p + i ), i.e. 0 gets printed. Then the control reaches the incrementation part of the for loop, where p++ increments p to 6006, and i++ increments i to 1. Next, once again the condition is tested. This time p + i gives 6008 (since p is 6006 and i is 1) and arr + 4 gives 6012. Since the condition once again gets satisfied, the printf() prints out the value at ( *p + i ), i.e. 2. Similarly, next time around 4 gets printed and then the condition fails therefore the execution is terminated.

```
```c
(18) main()
{
    int arr[] = { 0, 1, 2, 3, 4 };
    int *ptr;
    for (ptr = arr + 4; ptr >= arr; ptr--)
        printf( "%d", *ptr );
}
```
```

Output

4 3 2 1 0

Explanation