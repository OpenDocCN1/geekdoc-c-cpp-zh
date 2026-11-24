
Here is a sample program that illustrates some of the common loop algorithms:

### ch04/grades.py

```
##
# This program computes information related to a sequence of grades obtained
# from the user. It computes the number of passing and failing grades,
# computes the average grade and finds the highest and lowest grade.
#
#
# Initialize the counter variables.
numPassing = 0
numFailing = 0

# Initialize the variables used to compute the average.
total = 0
count = 0

# Initialize the min and max variables.
minGrade = 100.0 # Assuming 100 is the highest grade possible.
maxGrade = 0.0

# Use an event-controlled loop with a priming read to obtain the grades.
grade = float(input("Enter a grade or -1 to finish: "))
while grade >= 0.0 :
    # Increment the passing or failing counter.
    if grade >= 60.0 :
        numPassing = numPassing + 1
    else :
        numFailing = numFailing + 1

    # Determine if the grade is the min or max grade.
    if grade < minGrade :
        minGrade = grade
    if grade > maxGrade :
        maxGrade = grade

    # Add the grade to the running total.
    total = total + grade
    count = count + 1

    # Read the next grade.
    grade = float(input("Enter a grade or -1 to finish: "))

# Print the results.
if count > 0 :
    average = total / count
    print("The average grade is %.2f" % average)
    print("Number of passing grades is", numPassing)
    print("Number of failing grades is", numFailing)
    print("The maximum grade is %.2f" % maxGrade)
    print("The minimum grade is %.2f" % minGrade)
```

![](img/750b92790cdabe8df976962ba8bc905d_199_0.png)

- 20. What total is computed when no user input is provided in the algorithm in Section 4.5.1?

- 21. How do you compute the total of all positive inputs?

- 22. Why is the input string in the algorithm in Section 4.5.2 converted to an integer inside the loop instead of immediately when the value is read from the user?

- 23. What is wrong with the following loop for finding the smallest input value?

    ```
    smallest = 0
    inputStr = input("Enter a value: ")
    while inputStr != "":
        value = int(inputStr)
        if value < smallest :
            smallest = value
        inputStr = input("Enter a value: ")
    ```

- 24. What happens with the algorithm in Section 4.5.4 when no input is provided at all? How can you overcome that problem?

Practice It
Now you can try these exercises at the end of the chapter: P4.2, P4.5.

## 4.6 The for Loop

Often, you will need to visit each character in a string. The for loop (see Syntax 4.2) makes this process particularly easy to program. For example, suppose we want to print a string, with one character per line. We cannot simply print the string using the print function. Instead, we need to iterate over the characters in the string and print each character individually. Here is how you use the for loop to accomplish this task:

```
stateName = "Virginia"
for letter in stateName :
    print(letter)
```

which results in the output

```
V
i
r
g
i
n
i
a
```

![](img/750b92790cdabe8df976962ba8bc905d_200_0.png)

The loop body is executed for each character in the string stateName, starting with the first character. At the beginning of each loop iteration, the next character is assigned to the variable letter. Then the loop body is executed. You should read this loop as "for each letter in stateName". This loop is equivalent to the following while loop that uses an explicit index variable:

```
i = 0
while i < len(stateName) :
    letter = stateName[i]
    print(letter)
    i = i + 1
```

Note an important difference between the for loop and the while loop. In the for loop, the element variable is assigned stateName[0], stateName[1], and so on. In the while loop, the index variable i is assigned 0, 1, and so on.

### Syntax 4.2 for Statement

![](img/750b92790cdabe8df976962ba8bc905d_201_0.png)

> The for loop is used to iterate over the elements of a container.

The for loop can be used to iterate over the contents of any **container**, which is an object that contains or stores a collection of elements. Thus, a string is a container that stores the collection of characters in the string. In later chapters, we will explore other types of containers available in Python.

As you have seen in prior sections, count-controlled loops that iterate over a range of integer values are very common. To simplify the creation of such loops, Python provides the range function for generating a sequence of integers that can be used with the for loop. The loop

```
for i in range(1, 10) :   # i = 1, 2, 3, ..., 9
    print(i)
```

prints the sequential values from 1 to 9. The range function generates a sequence of values based on its arguments. The first argument of the range function is the first value in the sequence. Values are included in the sequence while they are less than the second argument. This loop is equivalent to the following while loop:

```
i = 1
while i < 10 :
    print(i)
    i = i + 1
```

Note that the ending value (the second argument to the range function) is not included in the sequence, so the equivalent while loop stops before reaching that value, too.

By default, the range function creates the sequence in steps of 1. This can be changed by including a step value as the third argument to the function:

```
for i in range(1, 10, 2) :   # i = 1, 3, 5, ..., 9
    print(i)
```

Now, only the odd values from 1 to 9 are printed. We can also have the for loop count down instead of up:

```
for i in range(10, 0, -1) :   # i = 10, 9, 8, ..., 1
    print(i)
```

Finally, you can use the range function with a single argument. When you do, the range of values starts at zero.

```
for i in range(10) :   # i = 0, 1, 2, ..., 9
    print("Hello")   # Prints Hello ten times
```

### Syntax 4.3 for Statement with range Function

```
Syntax for variable in range(...) :
    statements

for i in range(5) :
    print(i) # Prints 0 1 2 3 4

for i in range(1, 5) :
    print(i) # Prints 1 2 3 4

for i in range(1, 11, 2) :
    print(i) # Prints 1 3 5 7 9
```

In this form, the sequence is the values from 0 to one less than the argument, in steps of 1. This form is very useful when we need to simply execute the body of a loop a given number of times, as in the preceding example. See Table 2 for additional examples.

Here is a typical use of the for loop. We want to print the balance of our savings account over a period of years, as shown in this table:

| Year | Balance |
|---|---|
| 1 | 10500.00 |
| 2 | 11025.00 |
| 3 | 11576.25 |
| 4 | 12155.06 |
| 5 | 12762.82 |

The for loop pattern applies because the variable year starts at 1 and then moves in constant increments until it reaches the target:

```
for year in range(1, numYears + 1) :
    Update balance.
    Print year and balance.
```

Following is the complete program. Figure 4 shows the corresponding flowchart.

![](img/750b92790cdabe8df976962ba8bc905d_202_0.png)

Figure 4 Flowchart of a for Loop

### ch04/investment.py

```
## This program prints a table showing the growth of an investment.
#
# Define constant variables.
RATE = 5.0
INITIAL_BALANCE = 10000.0
# Obtain the number of years for the computation.
numYears = int(input("Enter number of years: "))
# Print the table of balances for each year.
balance = INITIAL_BALANCE
for year in range(1, numYears + 1) :
    interest = balance * RATE / 100
    balance = balance + interest
    print("%4d %10.2f" % (year, balance))
```

### Program Run

```
Enter number of years: 10
1 10500.00
2 11025.00
3 11576.25
4 12155.06
5 12762.82
6 13400.96
7 14071.00
8 14774.55
9 15513.28
10 16288.95
```

### Table 2 for Loop Examples

| Loop | Values of i | Comment |
| :--- | :--- | :--- |
| `for i in range(6) :` | 0, 1, 2, 3, 4, 5 | Note that the loop executes 6 times. |
| `for i in range(10, 16) :` | 10, 11, 12, 13, 14, 15 | The ending value is never included in the sequence. |
| `for i in range(0, 9, 2) :` | 0, 2, 4, 6, 8 | The third argument is the step value. |
| `for i in range(5, 0, -1) :` | 5, 4, 3, 2, 1 | Use a negative step value to count down. |

- 25. Write the for loop of the investment.py program as a while loop.

- 26. How many numbers does the following loop print?

    ```
    for n in range(10, -1, -1) :
        print(n)
    ```

- 27. Write a for loop that prints all even numbers between 10 and 20 (inclusive).

- 28. Write a for loop that computes the total of the integers from 1 to n.
