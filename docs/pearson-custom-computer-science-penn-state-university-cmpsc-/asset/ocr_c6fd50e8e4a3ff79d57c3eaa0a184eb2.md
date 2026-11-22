# Program 19 (continued)

```
10 B_SCORE = 80,
11 C_SCORE = 70,
12 D_SCORE = 60,
13 MIN_SCORE = 0, // Minimum valid score
14 MAX_SCORE = 100; // Maximum valid score
15
16 int testScore; // To hold a numeric test score
17
18 // Get the user's test score.
19 cout << "Enter your numeric test score and I will\n"
20 << "tell you the letter grade you earned: ";
21 cin >> testScore;
22
23 // Validate the input and determine the grade.
24 if (testScore >= MIN_SCORE && testScore <= MAX_SCORE)
25 {
26 // Determine the letter grade.
27 if (testScore >= A_SCORE)
28 cout << "Your grade is A.\n";
29 else if (testScore >= B_SCORE)
30 cout << "Your grade is B.\n";
31 else if (testScore >= C_SCORE)
32 cout << "Your grade is C.\n";
33 else if (testScore >= D_SCORE)
34 cout << "Your grade is D.\n";
35 else
36 cout << "Your grade is F.\n";
37 }
38 else
39 {
40 // An invalid score was entered.
41 cout << "That is an invalid score. Run the program\n"
42 << "again and enter a value in the range of\n"
43 << MIN_SCORE << " through " << MAX_SCORE << ".\n";
44 }
45
46 return 0;
47 }
```

# Program Output with Example Input Shown in Bold

Enter your numeric test score and I will
tell you the letter grade you earned: -1 [Enter]
That is an invalid score. Run the program
again and enter a value in the range of
0 through 100.

# Program Output with Example Input Shown in Bold

Enter your numeric test score and I will
tell you the letter grade you earned: 81 [Enter]
Your grade is B.