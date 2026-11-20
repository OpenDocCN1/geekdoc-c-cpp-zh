```
printf("You entered
1\n"); break; case 2:
printf("You entered
2\n"); break; case 3:
printf("You entered
3\n"); break; default:
printf("Invalid choice\n");
}
return 0;
}
```

In this example, the user is prompted to enter a number. The switch statement then checks the value of choice and executes the corresponding block of code based on the case. If choice is 1, it prints "You entered 1", if it's 2, it prints "You entered 2", and so on. If the value of choice doesn't match any of the cases, the default block is executed, printing "Invalid choice." Now, let's break down how switch works:

+   - The expression within the switch statement is evaluated once.
+   - The value of the expression is compared with the values of each case.
+   - If a match is found, the corresponding block of code is executed.
+   - The break statement is used to exit the switch statement. If break is omitted, the control will fall through to subsequent cases until a break or the end of the switch is encountered. If no case matches and there is a default case, its block is executed.
+   - Using switch can make code more readable and concise when dealing with multiple conditions that involve comparing a variable to constant values.

# C While Loop

The while loop is a fundamental control flow structure in C used for repeated execution of a block of code as long as a specified condition is true.

+   1.Syntax: