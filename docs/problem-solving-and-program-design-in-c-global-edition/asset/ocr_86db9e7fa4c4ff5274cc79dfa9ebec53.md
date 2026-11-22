# Self-Check

1. Give an example of data the user could enter for the storage tank monitoring program that would cause function monitor_gas to return without executing the body of the for loop.

2. Correct the syntax and logic of the code that follows so that it prints all multiples of 4 from 0 through 100:

```
for sum = 0;
    sum < 100;
    sum += 4;
printf("%d\n", sum);
```

3. What output is displayed if this list of data is used for the program in Fig. 5.9?

8350.8
7581.0
7984.2

4. How would you modify the program in Fig. 5.9 so that it also determines the number of deliveries (count_deliv) made before the gasoline supply drops below the minimum? Which is the loop control variable, current or count_deliv?

# Programming

1. There are 9,870 people in a town whose population increases by 10% each year. Write a loop that displays the annual population and determines how many years (count_years) will it take for the population to surpass 30,000.

2. Rewrite the payroll program (Fig. 5.5), moving the loop processing into a function subprogram. Return the total payroll amount as the function result.

# 5.6 Loop Design

Being able to analyze the operation of a loop is one thing; designing your own loops is another. In this section, we will consider the latter. The comment that precedes the call to function monitor_gas in Fig. 5.9 is a good summary of the purpose of the loop in this function.

```
/* Subtract amounts removed and display amount remaining
as long as minimum supply remains. */
```

Let's see how the problem-solving questions suggested in Sections 1.5 and 5.1 can help us formulate a valid loop structure. As always, the columns labeled “Answer”