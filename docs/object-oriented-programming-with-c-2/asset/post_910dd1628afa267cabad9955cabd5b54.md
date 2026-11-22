
```
if (number < 0)
    continue;
    sum += number;
}
cout << " sum of +ve numbers = " << sum;
return 0;
}
```

### Input-Output:

```
Enter no. of numbers
5
Enter 5 numbers
1
2
3
-4
5
sum of +ve numbers = 11
```

### Explanation

In Program 6.10, n, i, sum and number are declared to be variables of int type. The variable n is to accept the no. of values to be summed up; the variable number is to collect n numbers on one by one basis; i is to range from 1 to n in the loop used and sum is to collect the sum of only the positive numbers out of 10 numbers entered.

Following is the segment of the program responsible for the summation:

```
for(i = 1; i <= n; i++)
{
    cin >> number;
    if (number < 0)
        continue;
        sum += number;
}
```

Using the above for loop, we accept n numbers and find their sum. During the course of accepting the numbers, if positive numbers are entered, they are added to the variable sum. But if a negative number is entered, then the control reaches the continue statement, which, when executed causes the skipping of the statements following it within the loop, and causes the control to be transferred back to the beginning of the loop, so that the loop continues with its next iteration. This continues as long as the test-expression of the loop evaluates to true. Once it evaluates to false, the loop exits. The value of sum, the sum of only positive numbers, is then displayed.

## 6.6.3 Difference between break and continue Statements

The difference between break statement and continue statement is tabulated in Table 6.1.

## Table 6.1 Difference between break and continue Statements

| The break statement | The continue statement |
|---|---|
| 1. It can be used in switch statement. | 1. It can not be used in switch statement. |
| 2. It causes premature exit of the loop enclosing it. | 2. It causes skipping of the statements following it in the body of the loop. |
| 3. The control is transferred to the statement following the loop. | 3. The control is transferred back to the loop. |
| 4. The loop may not complete the intended no. of iterations. | 4. The loop completes the intended no. of iterations. |

## 6.7 Nesting of Loops

We now know that looping refers to repeated execution of a block of statements as long as some condition is true. In all our earlier programs on looping structures, we used a single loop to repeatedly execute a block of statements. There are many programming circumstances which require repeated execution of a block of statements itself to be repeated a known number of times or as long as some other condition is true. In these circumstances, we naturally need to enclose one loop within another loop. C++ allows this. Enclosing one loop within another loop is called **nesting of loops**. The enclosing loop is called **outer-loop** and the enclosed loop is called **inner-loop**.

Suppose we are asked to write a program to generate multiplication table of a number n, the program segment would be

```
for (i = 1; i <= 10; i++)
{
    p = n * i;
    cout << p << endl;
}
```

What if we want to generate multiplication tables of numbers of a range of numbers, say, 11 to 20? The direct option would be using the earlier program segment 10 times, one for each number in the range. The problem with this approach is duplication of the program segment, which in turn results in consumption of more memory space. This problem can be solved by embedding the program segment within another loop as follows:

```
for (i = 11; i <= 20; i++)
{
    for (j = 1; j <= 10; j++)
    {
        p = i * j;
        cout << p << endl;
    }
}
```

Here, for loop with the control variable j variable (inner-loop) is said to be nested within the for loop with the control variable i (outer-loop).

## Program 6.11 To Generate Multiplication Tables of a Range of Numbers

```
#include <iostream.h>
#include <iomanip.h>
int main(void)
{
   int m, n, i, j, p;
   cout << " Enter Lower limit" << endl;
   cin >> m;
   cout << " Enter Upper limit" << endl;
   cin >> n;
   for(i = m; i <= n; i++)
   {
      for(j = 1; j <= 10; j++)
      {
         p = i * j;
         cout << setw(4) << p;
      }
      cout << endl;
   }
   return 0;
}
```

### Input-Output:

Enter Lower limit
5
Enter Upper limit
10
5 10 15 20 25 30 35 40 45 50
6 12 18 24 30 36 42 48 54 60
7 14 21 28 35 42 49 56 63 70
8 16 24 32 40 48 56 64 72 80
9 18 27 36 45 54 63 72 81 90
10 20 30 40 50 60 70 80 90 100

### Explanation

The variables m, n, i, j and p are declared to be variables of int type. The variables m and n are to collect the lower limit and upper limit of the range of values, multiplication tables of which are to be generated. Since the task is to generate multiplication tables of the given range of numbers, we need to nest one loop within another. The outer loop is to select each number in the range and the inner loop is to generate the multiplication table of the number selected by the outer loop. The variables i and j are used as the control variables in the outer loop and the inner loop respectively. The variable p is used in the process of obtaining the products.

In the outer loop, when i takes m, the lower limit, the inner loop generates the multiplication table of m. Once the inner loop completes, control goes to the outer loop again. i gets incremented, it becomes m+1. Then the inner loop generates the multiplication table of m+1. This continues as long as the test-expression of the outer loop evaluates to true. Once it evaluates to false, the outer loop is exited, by which time, multiplication tables of all the numbers in the range [m–n] have been generated.

## Program 6.12 To Generate Prime Numbers within a Range of Numbers

```
#include <iostream.h>
int main(void)
{
 int m, n, i, j, k, flag;
 cout << "Enter Lower limit" << endl;
 cin >> m;
 cout << "Enter Upper limit" << endl;
 cin >> n;
 cout << n;
 cout << " prime numbers between" << m << "and" << n << endl;
 for(i = m; i <= n; i++)
 {
 flag = 1;
 for(j = 2; (j <= i / 2) && flag; j++)
 {
 if ( i % j == 0)
 flag = 0;
 }
 if (flag)
 cout << i << endl;
 }
 return 0;
}
```

### Input-Output:

Enter Lower limit
10
Enter Upper limit
20
prime numbers between 10 and 20
11
13
17
19

### Explanation

The variables m, n, i, j and flag are declared to be variables of int type. The variables m and n are to collect the lower limit and upper limit of the range of values, within which prime numbers are to be generated. Since the task is to generate prime numbers within the given range of numbers, we need to nest one loop within another. The outer loop is to select each number in the range and the inner loop is to find whether the number selected by the outer loop is prime or not. The variables i and j are used as the control variables in the outer loop and the inner loop respectively. The variable flag is used in the process of finding out prime numbers.

In the outer loop, when i takes m, the lower limit, the inner loop finds out whether m is prime or not. The value of flag tells this. If flag retains 1 then m is prime if it gets 0 within the inner loop then it is taken to be not prime. Outside the inner loop, if the value of flag is found to be equal to 1 then m is displayed as prime otherwise m is not displayed at all. Control goes back to the outer loop again. i gets incremented, it becomes m + 1. The inner loop finds out whether m + 1 is prime or not. If it is found to be prime, it is displayed. This continues as long as the test-expression of the outer loop evaluates to true. Once it evaluates to false, the outer loop is exited, by which time, all the prime numbers in the range [m-n] have been generated.

## 6.7.1 Jumps in Nested Loops

The break statement in nested loops: We have understood the working of the break statement in relation to a single loop. Many programming circumstances call for its usage even when the loops are nested. It is important to note that the break statement affects only the loop in which it is enclosed.

```
for(initialization1; test-expression1; updation1)
{
    for(initialization2; test-expression2; updation2)
    {
        if (test-expression3)
            break;
    }
    statements;
}

for(initialization1; test-expression1; updation1)
{
    for(initialization2; test-expression2; updation2)
    {
        statements2;
    }
    if(test-expression3)
        break;
    statements;
}
```

## Program 6.13 To Illustrate break Statement in the Case of Nested Loops

```
#include <iostream.h>
int main(void)
{
    int number, i, j, sum;
    for(i = 1; i <= 2; i++) /* Outer loop */
    {
        sum = 0;
        cout << "Enter five numbers for set-number" << i << endl;
        for(j = 1; j <= 5; j++) /* Inner loop */
        {
            cin >> number;
            if (number < 0)
```
