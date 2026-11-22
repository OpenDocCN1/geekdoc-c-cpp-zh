```
if (number < 0)
    continue;
    sum += number;
}
cout << " sum of +ve numbers = " << sum;
return 0;
}
```

# Input-Output:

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

# Explanation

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

# 6.6.3 Difference between break and continue Statements

The difference between break statement and continue statement is tabulated in Table 6.1.