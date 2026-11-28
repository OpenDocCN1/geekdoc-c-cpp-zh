# Program 4-8 (continued)

```
int main()
{
    // Create named constants to hold minimum
    // scores required for each letter grade.
    const int MIN_A_SCORE = 90,
              MIN_B_SCORE = 80,
              MIN_C_SCORE = 70,
              MIN_D_SCORE = 60;

    int testScore;   // Holds a numeric test score
    char grade;      // Holds a letter grade

    // Get the numeric score
    cout << "Enter your numeric test score and I will\n";
    cout << "tell you the letter grade you earned: ";
    cin >> testScore;

    // Determine the letter grade
    if (testScore >= MIN_A_SCORE)
       grade = 'A';

    if (testScore >= MIN_B_SCORE)
       grade = 'B';

    if (testScore >= MIN_C_SCORE)
       grade = 'C';

    if (testScore >= MIN_D_SCORE)
       grade = 'D';

    if (testScore >= 0)
       grade = 'F';

    // Display the letter grade
    cout << "Your grade is " << grade << ".\n";

    return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter your numeric test score and I will tell you
the letter grade you earned: 88[Enter]
Your grade is F.

In Program 4-8, all the if statements execute because they are individual statements. In the example output, testscore is assigned the value 88, yet the student receives an F. Here is what happens. First the program comes to the if statement on line 24. Because the student's score is not at least 90, the assignment statement on line 25 is skipped. Next the program comes to the if statement on line 27. Because the student's score is at least 80, the statement on line 28 executes and grade is assigned a 'B'. However, because none of the if