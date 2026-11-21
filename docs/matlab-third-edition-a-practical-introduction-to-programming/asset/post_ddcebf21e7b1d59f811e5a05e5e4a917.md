
and weakly to W, S, M, G, and K. It is also known that the second region (6–10) binds strongly to H, D, W, K, L, and A, and weakly to I, E, P, C, and T. The script prompts the user for two things: the region number and a character for the amino acid. The script should then determine whether the amino acid and the molecule results in a “strong” or “weak” binding.

- 20. In fluid dynamics, the Reynolds number Re is a dimensionless number used to determine the nature of a fluid flow. For an internal flow (e.g., water flow through a pipe), the flow can be categorized as follows:

| Re <= 2300 | Laminar Region |
| 2300 < Re <= 4000 | Transition Region |
| Re > 4000 | Turbulent Region |

Write a script that will prompt the user for the Reynolds number of a flow and will print the region flow is in. Would it be a good idea to write the selection statements using switch? Why or why not?

Global temperature changes have resulted in new patterns of storms in many parts of the world. Tracking wind speeds and a variety of categories of storms is important in understanding the ramifications of these temperature variations. Programs that work with storm data will use selection statements to determine the severity of storms and also to make decisions based on the data.

- 21. Whether a storm is a tropical depression, tropical storm, or hurricane is determined by the average sustained wind speed. In miles per hour, a storm is a tropical depression if the winds are less than 38 mph. It is a tropical storm if the winds are between 39 and 73 mph, and it is a hurricane if the wind speeds are >= 74 mph. Write a script that will prompt the user for the wind speed of the storm and will print which type of storm it is.

- 22. Clouds are generally classified as high, middle, or low level. The height of the cloud is the determining factor, but the ranges vary depending on the temperature. For example, in tropical regions the classifications may be based on the following height ranges (given in feet):

| low | 0–6500 |
| middle | 6500–20,000 |
| high | > 20,000 |

Write a script that will prompt the user for the height of the cloud in feet and print the classification.

- 23. The Beaufort Wind Scale is used to characterize the strength of winds. The scale uses integer values and goes from a force of 0, which is no wind, up to 12, which is a hurricane. The following script first generates a random force value. Then, it prints a message regarding what type of wind that force represents, using a switch statement. You are to re-write this switch statement as one nested if-else statement that accomplishes exactly the same thing. You may use else and/or elseif clauses.

```
ranforce = randi([0, 12]);
switch ranforce
    case 0
        disp('There is no wind')
    case {1,2,3,4,5,6}
        disp('There is a breeze')
    case {7,8,9}
        disp('This is a gale')
    case {10,11}
        disp('It is a storm')
    case 12
        disp('Hello, Hurricane!')
end
```

- 24. Re-write the following nested if-else statement as a switch statement that accomplishes exactly the same result for all possible values. Assume that val is an integer variable that has been initialized, and that “ok”, “xx”, “yy”, “tt”, and “mid” are functions. Write the switch statement in the most succinct way.

```
if val > 5
    if val < 7
        ok(val)
    elseif val < 9
        xx(val)
    else
        yy(val)
    end
else
    if val < 3
        yy(val)
    elseif val == 3
        tt(val)
    else
        mid(val)
    end
end
```

- 25. Rewrite the following **switch** statement as one nested **if-else** statement (**elseif** clauses may be used). Assume that there is a variable *letter* and that it has been initialized.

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

- 26. Rewrite the following nested **if-else** statement as a **switch** statement that accomplishes exactly the same thing. Assume that *num* is an integer variable that has been initialized and that there are functions f1, f2, f3, and f4. Do not use any **if** or **if-else** statements in the actions in the **switch** statement, only calls to the four functions.

```
if num < -2 || num > 4
    f1(num)
else
    if num < -2
        if num >= 0
            f2(num)
        else
            f3(num)
        end
    else
        f4(num)
    end
end
```

- 27. Write a script areaMenu that will print a list consisting of “cylinder”, “circle”, and “rectangle”. It prompts the user to choose one, and then prompts the user for the appropriate quantities (e.g., the radius of the circle) and then prints its area. If the user enters an invalid choice, the script simply prints an error message. The script should use a nested **if-else** statement to accomplish this. Here are two examples of running it (units are assumed to be inches).

```
>> areaMenu
Menu
1. Cylinder
2. Circle
3. Rectangle
Please choose one: 2
Enter the radius of the circle: 4.1
The area is 52.81

>> areaMenu
Menu
1. Cylinder
2. Circle
3. Rectangle
Please choose one: 3
Enter the length: 4
Enter the width: 6
The area is 24.00
```

- 28. Modify the areaMenu script to use a **switch** statement to decide which area to calculate.

- 29. Modify the areaMenu script (either version) to use the built-in **menu** function instead of printing the menu choices.

- 30. Write a script that prompts the user for a value of a variable x. Then, it uses the **menu** function to present choices between sin(x), 'cos(x)', and 'tan(x)'. The script will print whichever function of x the user chooses. Use an **if-else** statement to accomplish this.

- 31. Modify the previous script to use a **switch** statement instead.

- 32. Write a function that will receive one number as an input argument. It will use the **menu** function that will display 'Choose a function' and will have buttons labeled 'ceil', 'round', and 'sign'. Using a **switch** statement, the function will calculate and return the requested function (e.g., if 'round' is chosen, the function will return the rounded value of the input argument).

- 33. Modify the function in Exercise 32 to use a nested **if-else** statement instead.

- 34. Write a script that will prompt the user for a string and then print whether it was empty or not.

- 35. Write a function called makemat that will receive two row vectors as input arguments; from them create and return a matrix with two rows. You may not assume that the length of the vectors is known. Also, the vectors may be of different lengths. If that is the case, add 0's to the end of one vector first to make it as long as the other. For example, a call to the function might be:

```
>>makemat([1:4, 2:7])
ans =
 1  2  3  4  0  0
 2  3  4  5  6  7
```

## Loop Statements and Vectorizing Code

- looping statements
- counted loops
- conditional loops
- action
- vectorized code
- iterate
- loop or iterator variable
- echo printing
- running sum
- running product
- preallocate
- nested loop
- outer loop
- inner loop
- infinite loop
- factorial
- sentinel
- counting
- error-checking

### 5.1 The for Loop ......... 148
### 5.2 Nested for Loops ......... 155
### 5.3 while Loops ......... 162
### 5.4 Loops with Vectors and Matrices: Vectorizing ......... 172
### 5.5 Timing ......... 181

Consider the problem of calculating the area of a circle with a radius of 0.3 cm. A MATLAB® program is certainly not needed to do that; you'd use your calculator instead and punch in π * 0.3². However, if a table of circle areas is desired, for radii ranging from 0.1 cm to 100 cm in steps of 0.05 (e.g., 0.1, 0.15, 0.2, etc.), it would be very tedious to use a calculator and write it all down. One of the great uses of programming languages and software packages, such as MATLAB, is the ability to repeat a process such as this.

This chapter will cover statements in MATLAB that allow other statement(s) to be repeated. The statements that do this are called looping statements, or loops. There are two basic kinds of loops in programming: counted loops and conditional loops. A counted loop is a loop that repeats statements a specified number of times (so, ahead of time it is known how many times the statements are to be repeated). In a counted loop, for example, you might say "repeat these statements 10 times". A conditional loop also repeats statements, but ahead of time it is not known how many times the statements will need to be repeated. With a conditional loop, for example, you might say "repeat these statements until this condition becomes false". The statement(s) that are repeated in any loop are called the action of the loop.
