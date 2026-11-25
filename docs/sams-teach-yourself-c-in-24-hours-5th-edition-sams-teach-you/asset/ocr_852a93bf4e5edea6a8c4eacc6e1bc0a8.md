# LISTING 4.3 Continued

```
int grade;
std::cout << "Enter a grade (1-100): ";
std::cin >> grade;

if (grade >= 70)
    std::cout << "\nPass\n";
else
    std::cout << "\nFail\n";

return 0;
}
```

This program uses another part of the input-output library included by the directive in line 1: the std::cin function, which takes a line of user input. Line 6 displays a query to the user: “Enter a grade (1-100).” Line 7 uses std::cin to collect input from the user, storing it in the integer variable grade.

Grader displays different output depending on what the user entered as a grade. This variability employs the if-else conditional in lines 9-12.

Here’s an example of its output:

Enter a grade (1-100): 68
Fail

# Compound If Statements

Compound statements can be used anywhere in code that a single statement could be placed. The if and if-else conditionals often are followed by compound statements:

```
if (zombies == 0)
{
    std::cout << "No more zombies!\n";
    score += 5000;
}
```

This code does two things when zombies equals 0: It displays “No more zombies!” and adds 5000 to the variable score. If zombies does not equal 0, neither of these things occurs.

Any statement can be used with an if conditional, including another if conditional, clause, even another if or else statement.

The NewGrader program in Listing 4.4 expands Grader by displaying a different message for A, B, and C grades.