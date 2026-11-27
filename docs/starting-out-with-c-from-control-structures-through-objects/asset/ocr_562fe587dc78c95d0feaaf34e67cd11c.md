```
Program 4-15
(continued)
14     cout << "Are you employed? ";
15     cin >> employed;
16
17     cout << "Have you graduated from college "
18     << "in the past two years? ";
19     cin >> recentGrad;
20
21     // Determine the user's loan qualifications.
22     if (employed == 'Y' && recentGrad == 'Y')
23     {
24         cout << "You qualify for the special "
25         << "interest rate.\n";
26     }
27     else
28     {
29         cout << "You must be employed and have\n"
30         << "graduated from college in the\n"
31         << "past two years to qualify.\n";
32     }
33
34     return 0;

```

**Program Output with Example Input Shown in Bold**
Answer the following questions
with either Y for Yes or N for No.
Are you employed? **Y** [Enter]
Have you graduated from college in the past two years? **N** [Enter]
You must be employed and have
graduated from college in the
past two years to qualify.

**Program Output with Example Input Shown in Bold**
Answer the following questions
with either Y for Yes or N for No.
Are you employed? **N** [Enter]
Have you graduated from college in the past two years? **Y** [Enter]
You must be employed and have
graduated from college in the
past two years to qualify.

**Program Output with Example Input Shown in Bold**
Answer the following questions
with either Y for Yes or N for No.
Are you employed? **Y** [Enter]
Have you graduated from college in the past two years? **Y** [Enter]
You qualify for the special interest rate.

The message “You qualify for the special interest rate” is displayed only when both the expressions employed == 'Y' and recentGrad == 'Y' are true. If either of these is false, the message “You must be employed and have graduated from college in the past two years to qualify.” is printed.