25. Rewrite the following **switch** statement as one nested **if-else** statement (**elseif** clauses may be used). Assume that there is a variable *letter* and that it has been initialized.

```
```
switch letter
case 'x'
    disp('Hello')
case {'y', 'Y'}
    disp('Yes')
case 'Q'
    disp('Quit')
otherwise
    disp('Error')
end
```
```

26. Rewrite the following nested **if-else** statement as a **switch** statement that accomplishes exactly the same thing. Assume that *num* is an integer variable that has been initialized and that there are functions f1, f2, f3, and f4. Do not use any **if** or **if-else** statements in the actions in the **switch** statement, only calls to the four functions.

```
```
if num < -2 || num > 4
    f1(num)
else
    if num <- 2
        if num => 0
            f2(num)
        else
            f3(num)
        end
    else
        f4(num)
    end
end
```
```

27. Write a script areaMenu that will print a list consisting of “cylinder”, “circle”, and “rectangle”. It prompts the user to choose one, and then prompts the user for the appropriate quantities (e.g., the radius of the circle) and then prints its area. If the user enters an invalid choice, the script simply prints an error message. The script should use a nested **if-else** statement to accomplish this. Here are two examples of running it (units are assumed to be inches).