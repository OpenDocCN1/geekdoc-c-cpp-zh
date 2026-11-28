# LISTING 6.7 Continued

```
7:     std::cin >> grade;
8:     switch (grade)
9:     {
10:        case 'A':
11:           std::cout << "Finally!\n";
12:           break;
13:        case 'B':
14:           std::cout << "You can do better!\n";
15:           break;
16:        case 'C':
17:           std::cout << "I'm disappointed in you!\n";
18:           break;
19:        case 'D':
20:           std::cout << "You're not smart!\n";
21:           break;
22:        case 'F':
23:           std::cout << "Get out of my sight!\n";
24:           break;
25:        default:
26:           std::cout << "That's not even a grade!\n";
27:           break;
28:     }
29:     return 0;
30: }
```

This program asks a user to report a letter grade of A, B, C, D, or F, and then responds to this input with an abusive response. Here are three examples of output:

Enter your letter grade (ABCDF): C
I'm disappointed in you!

Enter your letter grade (ABCDF): F
Get out of my sight!

Enter your letter grade (ABCDF): Z
That's not even a grade!

The user is prompted for a letter. That letter is tested in the switch statement in line 8. The case statement on line 10 tests for the character 'A'. If it's a match, line 11 is executed, and the comment "Finally!" is displayed, and the break on the following line ends the statement.

The other four letter grades are tested in their own case sections. If none of these matches, the default section on lines 25-27 is executed.

# Summary

The loops and conditionals you learned about during this hour add considerable brainpower to C++ programs.

The while loop runs a block of code until a condition is no longer true. If the condition is never true, the code is never executed.