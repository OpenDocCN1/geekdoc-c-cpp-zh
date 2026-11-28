# Program 4-16 (continued)

```
// Check if the input is valid
if (testScore >= MIN_SCORE && testScore <= MAX_SCORE)
{
    // The score is valid, so determine the letter grade
    if (testScore >= A_SCORE)
        cout << "Your grade is A.\n";
    else if (testScore >= B_SCORE)
        cout << "Your grade is B.\n";
    else if (testScore >= C_SCORE)
        cout << "Your grade is C.\n";
    else if (testScore >= D_SCORE)
        cout << "Your grade is D.\n";
    else
        cout << "Your grade is F.\n";
}
else
{
    // An invalid score was entered
    cout << "That is an invalid score. Run the program\n"
        << "again and enter a value in the range of\n"
        << MIN_SCORE << " through " << MAX_SCORE << ".\n";
}
return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter your numeric test score and I will
tell you the letter grade you earned: -1[Enter]

That is an invalid score. Run the program
again and enter a value in the range of
0 through 100.

# Program Output with Different Example Input Shown in Bold

Enter your numeric test score and I will
tell you the letter grade you earned: 81[Enter]
Your grade is B.

In Chapter 5 you will learn an even better way to validate input data.

# 4.9 More About Blocks and Scope

CONCEPT: The scope of a variable is limited to the block in which it is defined.

C++ allows you to create variables almost anywhere in a program. It is a common practice to define all of a function's variables at the top of the function, right after the opening brace that marks the beginning of its body. However, especially in longer programs, variables are sometimes defined near the part of the program where they are used. This is permitted provided they are defined before they are used.