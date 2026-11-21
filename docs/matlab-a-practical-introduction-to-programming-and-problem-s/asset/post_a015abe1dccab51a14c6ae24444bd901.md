
29. Write a script areaMenu that will print a list consisting of “cylinder,” “circle” and “rectangle” It prompts the user to choose one, and then prompts the user for the appropriate quantities (e.g., the radius of the circle) and then prints its area. If the user enters an invalid choice, the script simply prints an error message. The script should use a nested if-else statement to accomplish this. Here are two examples of running it (units are assumed to be inches).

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

30. Modify the areaMenu script to use a switch statement to decide which area to calculate.

31. Modify the areaMenu script (either version) to use the built-in menu function to use instead of printing the menu choices.

32. Write a script that prompts the user for a value of a variable x. Then, it uses the menu function to present choices between “sin(x)”, “cos(x)”, and “tan(x)”. The script will print whichever function of x the user chooses. Use an if-else statement to accomplish this.

33. Modify the above script to use a switch statement instead.

34. Write a function that will receive one number as an input argument. It will use the menu function that will display “Choose a function” and will have buttons labeled “ceil”, “round”, and “sign”. Using a switch statement, the function will then calculate and return the requested function (e.g., if “round” is chosen, the function will return the rounded value of the input argument).

35. Modify the function in Question 34 to use a nested if-else statement instead.

### 36. Simplify this statement:

```
if num < 0
   num = abs(num);
else
   num = num;
end
```

### 37. Simplify this statement:

```
if val >= 4
   disp('OK')
elseif val < 4
   disp('smaller')
end
```

## Loop Statements

| looping statements | running sum | outer loop |
| counted loops | running product | inner loop |
| conditional loops | factorial | infinite loop |
| action | preallocate | counting |
| iterate | echo printing | error-checking |
| loop or iterator variable | nested loop | |

| 4.1 The For Loop | 116 |
| 4.2 Nested For Loops | 128 |
| 4.3 While Loops | 139 |

Consider the problem of calculating the area of a circle with a radius of 0.3 centimeters. A MATLAB program certainly is not needed to do that; you'd use your calculator instead, and punch in $\pi * 0.3^2$. However, if a table of circle areas is desired, for radii ranging from 0.1 centimeters to 100 centimeters in steps of 0.05 (e.g., 0.1, 0.15, 0.2, etc.), it would be very tedious to use a calculator and write it all down. One of the great uses of a computer program such as MATLAB is the ability to repeat a process such as this.

This chapter will cover statements in MATLAB that allow other statement(s) to be repeated. The statements that do this are called *looping statements*, or *loops*. There are two basic kinds of loops in programming: *counted loops* and *conditional loops*. A counted loop is a loop that repeats statements a specified number of times (so, ahead of time it is known how many times the statements are to be repeated). In a counted loop, for example, you might say "repeat these statements 10 times." A conditional loop also repeats statements, but ahead of time it is not known *how many* times the statements will need to be repeated. With a conditional loop, for example, you might say "repeat these statements until this condition becomes false." The statement(s) that are repeated in any loop are called the *action* of the loop.

There are two different loop statements in MATLAB: the **for** statement and the **while** statement. In practice, the **for** statement is usually used as the counted loop, and the **while** is used as the conditional loop. To keep it simple, that is how they will be presented here.

## 4.1 THE FOR LOOP

The **for** statement, or the **for** loop, is used when it is necessary to repeat statement(s) in a script or function, and when it is known ahead of time how many times the statements will be repeated. The statements that are repeated are called the action of the loop. For example, it may be known that the action of the loop will be repeated five times. The terminology used is that we **iterate** through the action of the loop five times.

The variable that is used to iterate through values is called a **loop variable**, or an **iterator variable**. For example, the variable might iterate through the integers 1 through 5 (e.g., 1, 2, 3, 4, and then 5). Although variable names in general should be mnemonic, it is common for an iterator variable to be given the name i (and if more than one iterator variable is needed, i, j, k, l, etc.). This is historical, and is because of the way integer variables were named in Fortran. However, in MATLAB both i and j are built-in values for √-1, so using either as a loop variable will override that value. If that is not an issue, then it is okay to use i as a loop variable.

The general form of the **for** loop is

```
for loopvar = range
    action
end
```

where *loopvar* is the loop variable, “range” is the range of values through which the loop variable is to iterate, and the action of the loop consists of all statements up to the **end**. Just like if statements, the action is indented to make it easier to see. The range can be specified using any vector, but normally the easiest way to specify the range of values is to use the colon operator.

For instance, the following prints a column of numbers from 1 to 5:

```
for i = 1:5
    fprintf('%d\n',i)
end
```

This loop could be entered in the Command Window, although like if and switch statements, loops will make more sense in scripts and functions. In the Command Window, the results would appear after the **for** loop:

```
>> for i = 1:5
    fprintf('%d\n',i)
end
```

- 1
- 2
- 3
- 4
- 5

What the **for** statement accomplished was to print the value of $i$ and then the newline character for every value of $i$, from 1 through 5 in steps of 1. The first thing that happens is that $i$ is initialized to have the value 1. Then, the action of the loop is executed, which is the **fprintf** statement that prints the value of 1 (**i**), and then the newline character to move the cursor down. Then, $i$ is incremented to have the value of 2.

Next, the action of the loop is executed, which prints 2 and the newline. Then, $i$ is incremented to 3 and that is printed, then $i$ is incremented to 4 and that is printed, and finally $i$ is incremented to 5 and that is printed. The final value of $i$ is 5; this value can be used once the loop has finished.

### QUICK QUESTION!

How could you print the following column of integers?

- 0
- 50
- 100
- 150
- 200

**Answer:** In a loop, you could print these values starting at 0, incrementing by 50, and ending at 200. Each is printed using a field width of 3.

```
>> for i = 0:50:200
    fprintf('%3d\n', i)
end
```

## 4.1.1 Finding sums and products

A very common application of a **for** loop is to calculate sums and products. For example, instead of just printing the integers 1 through 5, we could calculate the sum of the integers 1 through 5 (or, in general, 1 through $n$ where $n$ is any positive integer). Basically, we want to implement

\(\sum_{i=1}^{n} i\)

or calculate the sum $1 + 2 + 3 + ... + n$.

To do this, we need to add each value to a **running sum**. A running sum keeps changing, as we keep adding to it. First the sum has to be initialized to 0, then in this case it will be 1 (0 + 1), then 3 (0 + 1 + 2), then 6 (0 + 1 + 2 + 3), and so forth.

In a function to calculate the sum, we need a loop or iterator variable $i$, as before, and also a variable to store the running sum. In this case we will use the output argument `runsum` as the running sum. Every time through the loop,
