+   5. Rewrite the program segment that follows, using a for loop:

```
product = 1;
i = 0;
while (i < n) {
    scanf("%d", &a);
    if (a != 1)
        product *= a;
    ++i;
}
```

+   6. Rewrite this do-while loop, adding any missed semicolons.

```
do {
    printf("Number = %d\n.", num);
    num-- ) while (num > 0)
```

+   7. Write a do-while loop that repeatedly prompts for and takes input until a value in the range 0 through 15 inclusive is input. Include code that prevents the loop from executing forever on input of a wrong data type.

# Programming Projects

+   1. An integer n is divisible by 9 if the sum of its digits is divisible by 9. Develop a program to display each digit, starting with the rightmost digit. Your program should also determine whether or not the number is divisible by 9. Test it on the following numbers:
+   n = 154368
+   n = 621594
+   n = 123456
+   Hint: Use the % operator to get each digit; then use / to remove that digit. So 154368 % 10 gives 8 and 154368 / 10 gives 15436. The next digit extracted should be 6, then 3 and so on.

+   2. Redo programming project 1 by reading each digit of the number to be tested into a type char variable digit. Display each digit and form the sum of the numeric values of the digits. Hint: The numeric value of digit is (int) digit - (int) '0'.

+   3. Write a program to create an output file containing a customized loan amortization table. Your program will prompt the user to enter the amount borrowed (the principal), the annual interest rate, and the number of payments (n). To calculate the monthly payment, it will use the formula from Programming