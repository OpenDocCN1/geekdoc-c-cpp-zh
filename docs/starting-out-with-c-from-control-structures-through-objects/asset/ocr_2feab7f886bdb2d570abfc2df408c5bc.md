```
// ERROR! This if statement is missing its braces!
if (average > HIGH_SCORE)
    cout << "Congratulations!\n";
cout << "That's a high score.\n";
cout << "You deserve a pat on the back!\n";
return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter 3 test scores and I will average them 80 90 70 [Enter]
Your average is 80
That's a high score.
You deserve a pat on the back!

The cout statements in lines 25 and 26 are always executed, even when average is not greater than 95. Because the braces have been removed, the if statement only controls execution of line 24. This is illustrated in Figure 4-5.

# Figure 4-5

![](bbox=[0.2, 0.43, 0.82, 0.54])

# Checkpoint

www.myprogramminglab.com

+   4.10 Write an if statement that performs the following logic: if the variable sales is greater than 50,000, then assign 0.25 to the commissionRate variable, and assign 250 to the bonus variable.

+   4.11 The following code segment is syntactically correct, but it appears to contain a logic error. Can you find the error?

```
if (interestRate > .07)
    cout << "That account earns a $10 bonus.\n";
    balance += 10.0;
```