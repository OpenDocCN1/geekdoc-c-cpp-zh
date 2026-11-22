# FIGURE 6.7 (continued)

```
/* Compares values pointed to by smp and lgp and switches if necessary */
if (*smp > *lgp) {
    temp = *smp;
    *smp = *lgp;
    *lgp = temp;
}
```

Enter three numbers separated by blanks> 7.5 9.6 5.5
The numbers in ascending order are: 5.50 7.50 9.60

Each time function order executes, the smaller of its two argument values is stored in its first actual argument and the larger is stored in its second actual argument. Therefore, the function call

order(&num1, &num2);

stores the smaller of num1 and num2 in num1 and the larger in num2. In the sample run shown, num1 is 7.5 and num2 is 9.6, so these values are not changed by the function execution. However, the function call

order(&num1, &num3);

switches the values of num1 (initial value is 7.5) and num3 (initial value is 5.5). Table 6.3 traces the main function execution.

The body of function order is based on the if statement from Fig. 4.6. The function heading

```
void
order(double *smp, double *lgp) /* input/output */
```

# TABLE 6.3 Trace of Program to Sort Three Numbers

| Statement | num1 | num2 | num3 | Effect |
| :--- | :--- | :--- | :--- | :--- |
| `scanf("...", &num1, &num2, &num3);` | 7.5 | 9.6 | 5.5 | Enters data |
| `order(&num1, &num2);` | | | | No change |
| `order(&num1, &num3);` | 5.5 | 9.6 | 7.5 | Switches num1 and num3 |
| `order(&num2, &num3);` | 5.5 | 7.5 | 9.6 | Switches num2 and num3 |
| `printf("...", num1, num2, num3);` | | | | Displays 5.5 7.5 9.6 |