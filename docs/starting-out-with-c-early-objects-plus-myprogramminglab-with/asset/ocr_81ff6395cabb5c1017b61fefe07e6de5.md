# Program 4-11 (continued)

```
cout << "Are you employed? ";
cin >> employed;
cout << "Have you graduated from college in the past two years? ";
cin >> recentGrad;

// Determine the applicant's loan qualifications
if (employed == 'Y')
{
    if (recentGrad == 'Y') // Employed and a recent grad
    {
        cout << "You qualify for the special interest rate.\n";
    }
    else // Employed but not a recent grad
    {
        cout << "You must have graduated from college in the past\n";
        cout << "two years to qualify for the special interest rate.\n";
    }
}
else // Not employed
{
    cout << "You must be employed to qualify for the "
    << "special interest rate.\n";
}
return 0;
}
```

# Program Output with Example Input Shown in Bold

Answer the following questions
with either Y for Yes or N for No.
Are you employed? **N[Enter]**
Have you graduated from college in the past two years? **Y[Enter]**
You must be employed to qualify for the special interest rate.

# Program Output with Other Example Input Shown in Bold

Answer the following questions
with either Y for Yes or N for No.
Are you employed? **Y[Enter]**
Have you graduated from college in the past two years? **N[Enter]**
You must have graduated from college in the past
two years to qualify for the special interest rate.

# Program Output with Other Example Input Shown in Bold

Answer the following questions
with either Y for Yes or N for No.
Are you employed? **Y[Enter]**
Have you graduated from college in the past two years? **Y[Enter]**
You qualify for the special interest rate.

Let's take a closer look at this program. The if statement that begins on line 21 tests the expression employed == 'Y'. If the expression is true, the inner if statement that begins on line 23 is executed. However, if the outer expression is false, the program jumps to line 33 and executes the statements in the outer else block instead.