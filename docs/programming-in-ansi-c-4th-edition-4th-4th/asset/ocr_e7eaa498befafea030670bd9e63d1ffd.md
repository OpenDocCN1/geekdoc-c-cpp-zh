# Example 6.1 A program to evaluate the equation y = x^n when n is a non-negative integer, is given in Fig. 6.2

The variable y is initialized to 1 and then multiplied by x, n times using the while loop. The loop control variable count is initialized outside the loop and incremented inside the loop. When the value of count becomes greater than n, the control exits the loop.

```
Program
main()
{
    int count, n;
    float x, y;
    printf("Enter the values of x and n : ");
    scanf("%f %d", &x, &n);
    y = 1.0;
    count = 1; /* Initialisation */
    /* LOOP BEGINS */
    while ( count <= n ) /* Testing */
    {
        y = y*x;
        count++; /* Incrementing */
    }
    /* END OF LOOP */
    printf("%ln = %f; n = %d; x to power n = %f\n",x,n,y);
}
Output
Enter the values of x and n : 2.5 4
x = 2.500000; n = 4; x to power n = 39.062500
Enter the values of x and n : 0.5 4
x = 0.500000;n = 4.; x to power n = 0.062500
```

Fig. 6.2 Program to compute x to the power n using while loop

# 6.3 THE DO STATEMENT

The while loop construct that we have discussed in the previous section, makes a test of the condition before the loop is executed. Therefore, the body of the loop may not be executed at all if the condition is not satisfied at the very first attempt. On some occasions it might be necessary to execute the body of the loop before the test is performed. Such situations can be handled with the help of the do statement. This takes the form:

```
do
{
    body of the loop
}
while (test-condition);
```

On reaching the do statement, the program proceeds to evaluate the body of the loop first. At the end of the loop, the test-condition in the while statement is evaluated. If the condition is true, the program continues to evaluate the body of the loop once again. This process continues as long as the condition is true. When the condition becomes false, the loop will be terminated and the control goes to the statement that appears immediately after the while statement.

Since the test-condition is evaluated at the bottom of the loop, the do...while construct provides an exit-controlled loop and therefore the body of the loop is always executed at least once.

A simple example of a do...while loop is:

```
do
loop
printf ("Input a number\n");
number = getnum ();
while (number > 0);
```

This segment of a program reads a number from the keyboard until a zero or a negative number is keyed in, and assigned to the sentinel variable number.

The test conditions may have compound relations as well. For instance, the statement
while (number > 0 && number < 100);

in the above example would cause the loop to be executed as long as the number keyed in lies between 0 and 100.

Consider another example:

```
I = 1;
/* Initializing */
sum = 0;
do
```