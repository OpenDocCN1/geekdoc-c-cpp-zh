+   5. A function can take another function as a parameter.
+   6. Numerical analysis is the branch of mathematics and computer science that develops algorithms for mathematical computation. We demonstrated how to use the bisection method, a technique for iterative approximation of a root of the function.

# NEW C CONSTRUCTS

| Construct | Effect |
|---|---|
| **Counting for Loop**
```
for (num = 0;
     num < 26;
     ++num) {
   square = num * num;
   printf("%5d %5d\n", num,
          square);
}
``` | Displays 26 lines, each containing an integer from 0 to 25 and its square. |
| **Counting for Loop with a Negative Step**
```
for (volts = 20;
     volts >= -20;
     volts = -10) {
     current = volts / resistance;
     printf("%4d %8.3f\n", volts,
            current);
}
``` | For values of volts equal to 20, 10, 0, -10, -20, computes value of current and displays volts and current. |
| **Sentinel-Controlled while Loop**
```
product = 1;
printf("Enter %d to quit\n", SENTINEL);
printf("Enter first number> ");
scanf("%d", &dat);
while (dat != SENTINEL) {
     product = dat;
     printf("Next number> ");
     scanf("%d", &dat);
}
``` | Computes the product of a list of numbers. The product is complete when the user enters the sentinel value (SENTINEL). |
| **Endfile-Controlled while Loop**
```
sum = 0;
status = scanf("%d", &n);
while (status == 1) {
     sum += n;
     status =
     scanf("%d", &n);
}
``` | Accumulates the sum of a list of numbers input from a file. The sum is complete when scanf detects the endfile character or encounters erroneous data. |