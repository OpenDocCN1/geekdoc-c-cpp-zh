
This loop is executed 1000 times without producing any output; it simply causes a time delay. Notice that the body of the loop contains only a semicolon, known as a null statement. This can also be written as

```
for (i=1000; i > 0; i = i-1)
```

This implies that the C compiler will not give an error message if we place a semicolon mistake at the end of a for statement. The semicolon will be considered as a null statement and the program may produce some nonsense.

## Nesting of for Loops

Nesting of loops, that is one for statement within another for statement, is allowed in C. For example, two loops may be nested as follows:

![](img/acff8e5ea467309778ced9af87769659_88_0.png)

The nesting may continue up to any desired level. The loops should be properly indented so as to enable the reader to easily determine which statements are contained within each for statement. (ANSI C allows up to 15 levels of nesting. However, some compilers permit more). The program to print the multiplication table discussed in Example 6.2 can be written more concisely using nested statements as follows:

```
for (row = 1; row <= ROWMAX ; ++row)
{
    for (column = 1; column <= COLMAX ; ++column)
    {
        y = row * column;
        printf("%4d", y);
    }
    printf("\n");
}
```

The outer loop controls the rows while the inner loop controls the columns.

### Example 6.4

A class of n students take an annual examination in m subjects. A program to read the marks obtained by each student in various subjects and to compute and print the total marks obtained by each of them is given in Fig. 6.5.

The program uses two for loops, one for controlling the number of students and the other for controlling the number of subjects. Since both the number of students and the number of subjects are requested by the program, the program may be used for a class of any size and any number of subjects.

The outer loop includes three parts:

- 1. reading of roll-numbers of students, one after another;
- 2. inner loop, where the marks are read and totalled for each student; and
- 3. printing of total marks and declaration of grades.

### Program

```
#define FIRST 360
#define SECOND 240
main()
{
    int n, m, i, j;
    int roll_number, marks, total;
    printf("Enter number of students and subjects\n");
    scanf("%d %d", &n, &m);
    printf("\n");
    for (i = 1; i <= n; ++i)
    {
        printf("Enter roll_number : ");
        scanf("%d", &roll_number);
        total = 0 ;
        printf("Enter marks of %d subjects for ROLL NO %d\n",
        m, roll_number);
        for (j = 1; j <= m; ++j)
        {
            scanf("%d", &marks);
            total = total + marks;
        }
        printf("TOTAL MARKS = %d", total);
        if (total >= FIRST)
            printf(" First Division\n\n");
        else if (total >= SECOND)
            printf(" Second Division\n\n");
        else
            printf(" *** FAIL ***\n\n");
    }
}
```

Output
Enter number of students and subjects
3 6
Enter roll_number : 8701
Enter marks of 6 subjects for ROLL NO 8701
81 75 83 45 61 59
TOTAL MARKS = 404 ( First Division )
Enter roll_number : 8702
Enter marks of 6 subjects for ROLL NO 8702
51 49 55 47 65 41
TOTAL MARKS = 308 ( Second Division )
Enter roll_number : 8704
Enter marks of 6 subjects for ROLL NO 8704
40 39 31 47 39 25
TOTAL MARKS = 201 ( *** FAIL *** )

### Fig. 6.5 Illustration of nested for loops

## Selecting a loop

Given a problem, the programmer's first concern is to decide the type of loop structure to be used. To choose one of the three loop supported by C, we may use the following strategy:

- Analyse the problem and see whether it required a pre-test or post-test loop.
- If it requires a post-test loop, then we can use only one loop, do-while.
- If it requires a pre-test loop, then we have two choices: for and while.
- Decide whether the loop termination requires counter-based control or sentinel-based control.
- Use for loop if the counter-based control is necessary.
- Use while loop if the sentinel-based control is required.
- Note that both the counter-controlled and sentinel-controlled loops can be implemented by all the three control structures.

## 6.5 JUMPS IN LOOPS

Loops perform a set of operations repeatedly until the control variable fails to satisfy the test-condition. The number of times a loop is repeated is decided in advance and the test-condition is written to achieve this. Sometimes, when executing a loop it becomes desirable to skip a part of the loop or to leave the loop as soon as a certain condition occurs. For example, consider the case of searching for a particular name in a list containing, say, 100 names. A program loop written for reading and testing the names 100 times must be terminated as soon as the desired number is found. C permits a jump from one statement to another within a loop as well as a jump out of a loop.

### Jumping Out of a Loop

An early exit from a loop can be accomplished by using the break statement or the goto statement. We have already seen the use of the break in the switch statement and the goto in the if...else construct. These statements can also be used within while, do, or for loops. They are illustrated in Fig. 6.6 and Fig. 6.7.
When a break statement is encountered inside a loop, the loop is immediately exited and the program continues with the statement immediately following the loop. When the loops are nested, the break would only exit from the loop containing it. That is, the break will exit only a single loop.
Since a goto statement can transfer the control to any place in a program, it is useful to provide branching within a loop. Another important use of goto is to exit from deeply nested loops when an error occurs. A simple break statement would not work here.

![](img/acff8e5ea467309778ced9af87769659_89_0.png)

### Fig. 6.6 Exiting a loop with break statement

![](img/acff8e5ea467309778ced9af87769659_90_0.png)

### Example 6.5

The program in Fig. 6.8 illustrates the use of the break statement.

The program reads a list of positive values and calculates their average. The for loop written to read 1000 values. However, if we want the program to calculate the average of set of values less than 1000, then we must enter a 'negative' number after the last value in the list, to mark the end of input.

```
main()
{
    int m;
    float x, sum, average;
    printf("This program computes the average of a set of numbers\n");
    printf("Enter values one after another\n");
    printf("Enter a NEGATIVE number at the end.\n\n");
    sum = 0;
    for (m = 1 ; m < 1000 ; ++m)
    {
        scanf("%f", &x);
        if (x < 0)
            break;
        sum += x ;
    }
    average = sum/(float)(m-1);
    printf("\n");
    printf("Number of values = %d\n", m-1);
    printf("Sum = %f\n", sum);
    printf("Average = %f\n", average);
}
```

Output
This program computes the average of a set of numbers
Enter a value one after another
Enter a NEGATIVE number at the end.
21 23 24 22 26 22 -1
Number of values = 6
Sum = 138.000000
Average = 23.000000

### Fig. 6.8 Use of break in a program

Each value, when it is read, is tested to see whether it is a positive number or not. If it is positive, the value is added to the sum; otherwise, the loop terminates. On exit, the average of the values read is calculated and the results are printed out.

### Example 6.6

A program to evaluate the series
1/x = 1 + x + x^2 + x^3 + ..... + x^n

for -1 < x < 1 with 0.01 per cent accuracy. The goto statement is used to exit the loop on achieving the desired accuracy.

We have used the for statement to perform the repeated addition of the terms in the series. Since it is an infinite series, the evaluation of the function is terminated when the term x^n reaches the desired accuracy. The value of n that decides the number of loop operations is not known and therefore we have decided arbitrarily a value of 100, which may or may not result in the desired level of accuracy.

```
#define LOOP 100
#define ACCURACY 0.0001
main()
{
    int n;
    float x, term, sum;
    printf("Input value of x : ");
    scanf("%f", &x);
    sum = 0 ;
    for (term = 1, n = 1 ; n < LOOP ; ++n)
    {
        sum += term ;
        if (term < ACCURACY)
```
