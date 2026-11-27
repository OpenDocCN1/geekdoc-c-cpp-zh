```
// Get the three test scores.
cout << "Enter 3 test scores and I will average them ";
cin >> score1 >> score2 >> score3;

// Calculate and display the average score.
average = (score1 + score2 + score3) / 3.0;
cout << fixed << showpoint << setprecision(1);
cout << "Your average is " << average << endl;

// If the average is a high score, congratulate the user.
if (average > HIGH_SCORE)
    cout << "Congratulations! That's a high score!\n";

return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter 3 test scores and I will average them 80 90 70 [Enter]
Your average is 80.0

# Program Output with Different Example Input Shown in Bold

Enter 3 test scores and I will average them 100 100 100 [Enter]
Your average is 100.0
Congratulations! That's a high score!

Lines 22 and 23 cause the congratulatory message to be printed:

```
if (average > HIGH_SCORE)
    cout << "Congratulations! That's a high score!\n";
```

The cout statement in line 23 is executed only if the average is greater than 95, the value of the HIGH_SCORE constant. If the average is not greater than 95, the cout statement is skipped. Figure 4-4 shows the logic of this if statement.

# Figure 4-4

![](bbox=[0.345, 0.665, 0.665, 0.825])

Table 4-5 shows other examples of if statements and their outcomes.