# DISPLAY 4.5 Incorrectly Ordered Arguments (part 2 of 2)

```
cout << "You received a score of " << score << endl;
<< "Minimum to pass is " << need_to_pass << endl;

if (Letter_grade == 'P')
    cout << "You Passed. Congratulations!\n";
else
    cout << "Sorry. You failed.\n";

cout << letter_grade
    << " will be entered in your record.\n";

    return 0;
}

char grade(int received_par, int min_score_par)
{
    if (received_par >= min_score_par)
        return 'P';
    else
        return 'F';
}
```

# Sample Dialogue

Enter your score and the minimum needed to pass:
98 60
You received a score of 98
Minimum to pass is 60
Sorry. You failed.
F will be entered in your record.

Display 4.5, no compiler will complain about the ordering of the arguments, because the function argument types will match the formal parameter types no matter what order the arguments are in.

# Function Definition–Syntax Summary

Function declarations are normally placed before the main part of your program and function definitions are normally placed after the main part of your program (or, as we will see later in this book, in a separate file). Display 4.6 gives a summary of the syntax for a function declaration and definition. There is actually a bit more freedom than that display indicates. The declarations and executable statements in the function definition can be intermixed, as

![](bbox=[0.78, 0.83, 0.9, 0.89])