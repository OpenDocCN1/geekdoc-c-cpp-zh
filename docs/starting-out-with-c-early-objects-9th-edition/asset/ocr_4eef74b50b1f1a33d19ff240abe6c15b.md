# Program 4-12 (continued)

```
20 // Determine the applicant's loan qualifications
21 if (employed == 'Y' && recentGrad == 'Y') // Uses logical AND
22 cout << "\nYou qualify for the special interest rate.\n";
23 else
24 { cout << "\nYou must be employed and have graduated from college\n"
25 << "in the past two years to qualify "
26 << "for the special interest rate.\n";
27 }
28 return 0;
29 }
```

# Program Output with Example Input Shown in Bold

Answer the following questions
with either Y for Yes or N for No.
Are you employed? Y[Enter]
Have you graduated from college in the past two years? N[Enter]

You must be employed and have graduated from college
in the past two years to qualify for the special interest rate.

Note that although this program is similar to Program 4-11, it is not the exact logical equivalent. In Program 4-12 the following message displays any time the applicant does not qualify for the special rate: “You must be employed and have graduated from college in the past two years to qualify for the special interest rate.” Program 4-11 displays different messages when the loan applicant does not qualify, depending on why they failed to qualify.

# The || Operator

The || operator is known as the logical OR operator. It takes two expressions as operands and creates an expression that is true when either of the subexpressions is true. Here is an example of an if statement that uses the || operator:

```
if ((temperature < 20) || (temperature > 100))
cout << "The temperature is in the danger zone.";
```

The cout statement will be executed if temperature is less than 20 OR temperature is greater than 100. If either relational test is true, the entire expression is true and the cout statement is executed.

> NOTE: The two things being ORed should both be logical expressions that evaluate to true or false. It would not be correct to write the if condition like this:
> if (temperature < 20 || > 100)

> NOTE: There is no || key on the computer keyboard. Use two | symbols. This symbol is on the backslash key. Press Shift and backslash to type it.