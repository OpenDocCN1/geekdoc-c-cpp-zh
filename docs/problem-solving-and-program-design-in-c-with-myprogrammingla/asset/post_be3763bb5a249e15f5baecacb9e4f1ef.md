
generates the prompting message for entering the tank’s initial supply. Next, the starting supply entered by the program operator is scanned into variable `start_supply` and the main function calls `monitor_gas`.

In `monitor_gas`, the initialization expression of the `for` statement copies the starting supply into `current`, the loop control variable, giving `current` the value 8500.5. When the loop repetition condition

`current >= min_supply`

is first tested, it evaluates to true, causing the loop body (the compound statement in braces) to execute. The current supply is displayed followed by a prompting message. A value for gallons removed (5859.0), the value is converted to barrels, and this amount is displayed. When execution of the loop body is complete, the update expression of the `for` statement

`current -= remov_brls`

is executed, subtracting from the current supply the amount removed. The loop repetition condition is retested with the new value of `current` (8361.00). Since 8361.00 > 8000.0 is true, the loop body once again displays the current supply and processes a delivery of 7568.4 gallons, or 180.20 barrels. The value of `current` is then updated to 8180.80 barrels, which is still not below the minimum, so the loop body executes a third time, processing removal of 200.00 barrels. This time execution of the `for` statement update expression brings the value of `current` to 7980.80. The loop repetition condition is tested again: Since 7980.8 > 8000.0 is false, loop exit occurs, and the statements following the closing brace of the loop body are executed.

Just as in the counting loop shown in Fig. 5.5, there are three critical steps in Fig. 5.9 that involve the loop control variable `current`.

- `current` is initialized to the starting supply in the `for` statement initialization expression.
- `current` is tested before each execution of the loop body.
- `current` is updated (by subtraction of the amount removed) during each iteration.

Remember that steps similar to these appear in virtually every loop you write. The C `for` statement heading provides you with a designated place for each of the three steps.

## Program Style Performing Loop Processing in a Function Subprogram

In Fig. 5.9, function `monitor_gas` contains a `for` loop that performs the major program task—monitoring gasoline deliveries. The function result is the final value of the loop control variable, `current`. This program structure is fairly common and quite effective. Placing all loop processing in a function subprogram simplifies the main function.

## EXERCISES FOR SECTION 5.5

### Self-Check

- 1. Give an example of data the user could enter for the storage tank monitoring program that would cause function `monitor_gas` to return without executing the body of the `for` loop.

- 2. Correct the syntax and logic of the code that follows so that it prints all multiples of 4 from 0 through 100:

```
for sum = 0;
   sum < 100;
   sum += 4;
printf("%d\n", sum);
```

- 3. What output is displayed if this list of data is used for the program in Fig. 5.9?

```
8350.8
7581.0
7984.2
```

- 4. How would you modify the program in Fig. 5.9 so that it also determines the number of deliveries (`count_deliv`) made before the gasoline supply drops below the minimum? Which is the loop control variable, `current` or `count_deliv`?

### Programming

- 1. There are 9,870 people in a town whose population increases by 10% each year. Write a loop that displays the annual population and determines how many years (`count_years`) will it take for the population to surpass 30,000.

- 2. Rewrite the payroll program (Fig. 5.5), moving the loop processing into a function subprogram. Return the total payroll amount as the function result.

## 5.6 Loop Design

Being able to analyze the operation of a loop is one thing; designing your own loops is another. In this section, we will consider the latter. The comment that precedes the call to function `monitor_gas` in Fig. 5.9 is a good summary of the purpose of the loop in this function.

```
/* Subtract amounts removed and display amount remaining
   as long as minimum supply remains. */
```

Let's see how the problem-solving questions suggested in Sections 1.5 and 5.1 can help us formulate a valid loop structure. As always, the columns labeled “Answer” and “Implications ...” in Table 5.5 represent an individual problem solver’s thought processes and are not offered as the “one and only true path” to a solution.

### Sentinel-Controlled Loops

Many programs with loops input one or more additional data items each time the loop body is repeated. Often we don’t know how many data items the loop should process when it begins execution. Therefore, we must find some way to signal the program to stop reading and processing new data.

sentinel value an end marker that follows the last item in a list of data

One way to do this is to instruct the user to enter a unique data value, called a sentinel value, after the last data item. The loop repetition condition tests each data item and causes loop exit when the sentinel value is read. Choose the sentinel value carefully; it must be a value that could not normally occur as data.

| Question | Answer | Implications for the Algorithm |
|---|---|---|
| What are the inputs? | Initial supply of gasoline (barrels). Amounts removed (gallons). | Input variables needed: start_supply remov_gals Value of start_supply must be input once, but amounts removed are entered many times. |
| What are the outputs? | Amounts removed in gallons and barrels, and the current supply of gasoline. | Values of current and remov_gals are echoed in the output. Output variable needed: remov_brls |
| Is there any repetition? | Yes. One repeatedly 1. gets amount removed 2. converts the amount to barrels 3. subtracts the amount removed from the current supply 4. checks to see whether the supply has fallen below the minimum. | Program variable needed: min_supply |
| Do I know in advance how many times steps will be repeated? | No. | Loop will not be controlled by a counter. |
| How do I know how long to keep repeating the steps? | As long as the current supply is not below the minimum. | The loop repetition condition is current >= min_supply |

A loop that processes data until the sentinel value is entered has the form

- 1. Get a line of data.
- 2. while the sentinel value has not been encountered
- 3. Process the data line.
- 4. Get another line of data.

Note that this loop, like other loops we have studied, has an _initialization_ (step 1), a _loop repetition condition_ (step 2), and an _update_ (step 4). Step 1 gets the first line of data; step 4 gets all the other data lines and then tries to obtain one more line. This attempted extra input permits entry (but not processing) of the sentinel value. For program readability, we usually name the sentinel by defining a constant macro.

A program that calculates the sum of a collection of exam scores is a candidate for using a sentinel value. If the class is large, the instructor may not know the exact number of students who took the exam being graded. The program should work regardless of class size. The loop below uses _sum_ as an accumulator variable and _score_ as an input variable.

### Sentinel Loop

- 1. Initialize _sum_ to zero.
- 2. Get first _score_.
- 3. while _score_ is not the sentinel
- 4. Add _score_ to _sum_.
- 5. Get next _score_.

One is tempted to try the following algorithm that reverses the order of steps 4 and 5 so as to be able to omit the duplication of step 5 in step 2.

### Incorrect Sentinel Loop

- 1. Initialize _sum_ to zero.
- 2. while _score_ is not the sentinel
- 3. Get _score_.
- 4. Add _score_ to _sum_.

There are two problems associated with this strategy. First, with no initializing input statement, you will have no value for _score_ on which to judge the loop repetition condition when it is first tested. Second, consider the last two iterations of the loop. On the next-to-last iteration, the last data value is copied into _score_ and added to the accumulating _sum_; on the last iteration, the attempt to get another _score_ obtains the sentinel value. However, this fact will not cause the loop to exit until the loop repetition condition is tested again. Before exit occurs, the sentinel is added to _sum_. For these reasons, it is important to set up sentinel-controlled loops using the recommended structure: one input to get the loop going (the _initialization_ input), and a second to keep it going (the _updating_ input). The following program uses a
