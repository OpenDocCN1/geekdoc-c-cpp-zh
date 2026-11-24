```
switch (grade)
{
    case 'A' : cout << "Good Work";
    case 'B' : cout << "Average Work";
    case 'C' : cout << "Average Work";
    case 'D' : cout << "Poor Work";
    case 'F' : numberInTrouble++;
    default : cout << grade << " is not a valid letter grade.";
}
```

If grade happens to be 'H', control branches to the statement at the default label and the output is

H is not a valid letter grade.

Unfortunately, this case alternative is the only one that works correctly. If grade is 'A', the resulting output is:

Good WorkAverage WorkPoor WorkA is not a valid letter grade.

Remember—after a branch is taken to a specific case label, control proceeds sequentially until either a Break statement or the end of the Switch statement is encountered. Forgetting a Break statement in a case alternative is a very common source of errors in C++ programs.

On page 215 in Chapter 5, we showed a listing of a program that printed a message depending on the temperature and whether it was raining. Here is the same program using a Switch statement rather than Boolean assignment statements and If Statements.

![](bbox=[0.08, 0.53, 0.85, 0.95])