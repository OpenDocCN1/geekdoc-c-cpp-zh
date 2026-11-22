```
break;
sum = sum + number;
}
cout << "Sum of " << j-1 << " numbers in set-number"<< i
<< "= " << sum << endl;
}
return 0;
}
```

# Input-Output:

Enter five numbers for set-number1
1
2
3
-4
Sum of 3 numbers in set-number1 = 6
Enter five numbers for set-number2
1
2
3
4
-5
Sum of 4 numbers in set-number2 = 10

# Explanation

In Program 6.13, number, i, j and sum are declared to be variables of int type. The program is to accept two sets of numbers, each set consisting of maximum five numbers and find the sum of +ve numbers in each set before a -ve number is entered. It is important to note that the problem calls for nesting of two loops. The outer loop for selecting each set and the inner loop for enabling us to accept the elements of the set selected by the outer loop. The variables i and j act as the control variables of the outer loop and the inner loop respectively. The variable number is to collect each number of a set and sum to collect the sum of +ve numbers in the sets before a -ve number is entered.
Initially, the outer loop control variable i takes 1 representing the first set. The inner loop control variable j then ranges from 1 to 5 enabling us to accept up to five numbers of the first set and find the sum of the numbers. Importantly, within the inner loop, break statement is enclosed. It gets executed when the number entered is negative. So once a -ve number is entered for the set, the inner loop is prematurely exited. In which case, the variable sum would collect the sum of fewer than intended five numbers of the set. This is repeated even for the second set also.
Since break statement is enclosed within the inner loop, we notice that it causes the premature exit of the inner loop only.

# The continue statement in nested loops:

We have also understood the working of the continue statement in relation to a single loop. Many programming circumstances call for its usage even when the loops are nested. It is important to note that the continue statement also affects only the loop in which it is enclosed.