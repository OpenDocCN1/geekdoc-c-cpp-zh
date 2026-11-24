
- 23. The second statement calls int, not float. If the user were to enter a price such as 1.95, the program would be terminated with a “value error”.

- 24. There is no colon and space at the end of the prompt. A dialog would look like this: Please enter the number of cans:

- 25. The total volume is 10. There are four spaces between is and 10. One space originates from the format string (the space before s and %) and three spaces are added before 10 to achieve the field width of 5.

- 26. Here is a simple solution:
```
print("Bottles: %8d" % bottles)
print("Cans: %8d" % cans)
```
Note the spaces after Cans:. Alternatively, you can use format specifiers for the strings.
```
print("%-8s %8d" % ("Bottles:", bottles))
print("%-8s %8d" % ("Cans:", cans))
```

- 27. Here is one possible solution
```
canvas.drawRect(0, 0, 50, 50)
canvas.drawRect(0, 100, 50, 50)
```

- 28. The program shows three very elongated ellipses instead of the rectangles.

- 29. canvas.drawOval(75, 75, 50, 50)

- 30. canvas.drawLine(0, 0, 10, 30)
canvas.drawLine(10, 30, 20, 0)

- 31. canvas.drawText(0, 30, "V")

- 32. win = GraphicsWindow(200, 200)
canvas = win.canvas()
canvas.setColor("red")
canvas.drawRect(0, 0, 200, 200)
canvas.setColor("yellow")
canvas.drawRect(50, 50, 100, 100)

## CHAPTER 3

### DECISIONS

![](img/750b92790cdabe8df976962ba8bc905d_114_0.png)

### CHAPTER GOALS

- To implement decisions using if statements
- To compare integers, floating-point numbers, and strings
- To write statements using Boolean expressions
- To develop strategies for testing your programs
- To validate user input

### CHAPTER CONTENTS

- 3.1 THE IF STATEMENT 92
- Syntax 3.1: if Statement 94
- Common Error 3.1: Tabs 96
- Programming Tip 3.1: Avoid Duplication in Branches 96
- Special Topic 3.1: Conditional Expressions 97
- 3.2 RELATIONAL OPERATORS 97
- Common Error 3.2: Exact Comparison of Floating-Point Numbers 101
- Special Topic 3.2: Lexicographic Ordering of Strings 101
- How To 3.1: Implementing an if Statement 102
- Worked Example 3.1: Extracting the Middle 104
- 3.3 NESTED BRANCHES 106
- Programming Tip 3.2: Hand-Tracing 108
- 3.4 MULTIPLE ALTERNATIVES 109
- 3.5 PROBLEM SOLVING: FLOWCHARTS 112
- Computing & Society 3.1: Denver's Luggage Handling System 116
- 3.6 PROBLEM SOLVING: TEST CASES 116
- Programming Tip 3.3: Make a Schedule and Make Time for Unexpected Problems 117
- 3.7 BOOLEAN VARIABLES AND OPERATORS 118
- Common Error 3.3: Confusing and and or Conditions 121
- Programming Tip 3.4: Readability 122
- Special Topic 3.3: Chaining Relational Operators 122
- Special Topic 3.4: Short-Circuit Evaluation of Boolean Operators 123
- Special Topic 3.5: De Morgan's Law 123
- 3.8 ANALYZING STRINGS 124
- 3.9 APPLICATION: INPUT VALIDATION 127
- Special Topic 3.6: Terminating a Program 130
- Special Topic 3.7: Text Input in Graphical Programs 131
- Worked Example 3.2: Intersecting Circles 131
- Computing & Society 3.2: Artificial Intelligence 135

![](img/750b92790cdabe8df976962ba8bc905d_115_0.png)

One of the essential features of computer programs is their ability to make decisions. Like a train that changes tracks depending on how the switches are set, a program can take different actions depending on inputs and other circumstances.

In this chapter, you will learn how to program simple and complex decisions. You will apply what you learn to the task of checking user input.

### 3.1 The if Statement

The if statement allows a program to carry out different actions depending on input or other data to be processed.

The if statement is used to implement a decision (see Syntax 3.1 on page 94). When a condition is fulfilled, one set of statements is executed. Otherwise, another set of statements is executed.

Here is an example using the if statement: In many countries, the number 13 is considered unlucky. Rather than offending superstitious tenants, building owners sometimes skip the thirteenth floor; floor 12 is immediately followed by floor 14. Of course, floor 13 is not usually left empty or, as some conspiracy theorists believe, filled with secret offices and research labs. It is simply called floor 14. The computer that controls the building elevators needs to compensate for this foible and adjust all floor numbers above 13.

Let's simulate this process in Python. We will ask the user to type in the desired floor number and then compute the actual floor. When the input is above 13, then we need to decrement the input to obtain the actual floor.

![](img/750b92790cdabe8df976962ba8bc905d_115_1.png)

This elevator panel 'skips' the thirteenth floor. The floor is not actually missing—the computer that controls the elevator adjusts the floor numbers above 13.

![](img/750b92790cdabe8df976962ba8bc905d_115_2.png)

An if statement is like a fork in the road. Depending upon a decision, different parts of the program are executed.

### Figure 1
Flowchart for if Statement

![](img/750b92790cdabe8df976962ba8bc905d_116_0.png)

For example, if the user provides an input of 20, the program determines the actual floor as 19. Otherwise, we simply use the supplied floor number.

```
actualFloor = 0
if floor > 13 :
    actualFloor = floor - 1
else :
    actualFloor = floor
```

The flowchart in Figure 1 shows the branching behavior.

In our example, each branch of the if statement contains a single statement. You can include as many statements in each branch as you like. Sometimes, it happens that there is nothing to do in the else branch of the statement. In that case, you can omit it entirely, such as in this example:

```
actualFloor = floor
if floor > 13 :
    actualFloor = actualFloor - 1
```

See Figure 2 for the flowchart.

### Figure 2
Flowchart for if Statement
with No else Branch

![](img/750b92790cdabe8df976962ba8bc905d_116_1.png)

### Syntax 3.1 if Statement

```
Syntax if condition : statements   if condition : statements1
             statements              else :
                                      statements2
```

A condition that is true or false. Often uses relational operators:
== != < <= > >=
(See page 98).

Omit the else branch
if there is nothing to do.

The if and else clauses
must be aligned.

The color indicates
a compound statement.

If the condition is true, the statement(s)
in this branch are executed in sequence;
if the condition is false, they are skipped.

If the condition is false, the statement(s)
in this branch are executed in sequence;
if the condition is true, they are skipped.

```
if floor > 13 :
    actualFloor = floor - 1
else :
    actualFloor = floor
```

The following program puts the if statement to work. This program asks for the desired floor and then prints out the actual floor.

```
ch03/elevatorsim.py

##
# This program simulates an elevator panel that skips the 13th floor.
#
#
# Obtain the floor number from the user as an integer.
floor = int(input("Floor: "))
#
# Adjust floor if necessary.
if floor > 13 :
    actualFloor = floor - 1
else :
    actualFloor = floor
#
# Print the result.
print("The elevator will travel to the actual floor", actualFloor)
```

### Program Run

```
Floor: 20
The elevator will travel to the actual floor 19
```

The Python instructions we have used so far have been simple statements that must be contained on a single line (or explicitly continued to the next line—see Compound statements consist of a header and a statement block.

Special Topic 2.3). Some constructs in Python are **compound statements**, which span multiple lines and consist of a **header** and a **statement block**. The if statement is an example of a compound statement.

```
if totalSales > 100.0 : # The header ends in a colon.
    discount = totalSales * 0.05 # Lines in the block are indented to the same level
    totalSales = totalSales - discount
    print("You received a discount of ", discount)
```

Compound statements require a colon (:) at the end of the header. The statement block is a group of one or more statements, all of which are indented to the same indentation level. A statement block begins on the line following the header and ends at the first statement indented less than the first statement in the block. You can use any number of spaces to indent statements within a block, but all statements within the block must have the same indentation level. Note that comments are not statements and thus can be indented to any level.

Statement blocks, which can be nested inside other blocks, signal that one or more statements are part of the given compound statement. In the case of the if construct, the statement block specifies the instructions that will be executed if the condition is true or skipped if the condition is false.

![](img/750b92790cdabe8df976962ba8bc905d_118_0.png)

- 1. In some Asian countries, the number 14 is considered unlucky. Some building owners play it safe and skip both the thirteenth and the fourteenth floor. How would you modify the sample program to handle such a building?

- 2. Consider the following if statement to compute a discounted price:
```
if originalPrice > 100 :
    discountedPrice = originalPrice - 20
else :
    discountedPrice = originalPrice - 10
```
What is the discounted price if the original price is 95? 100? 105?

- 3. Compare this if statement with the one in Self Check 2:
```
if originalPrice < 100 :
    discountedPrice = originalPrice - 10
else :
    discountedPrice = originalPrice - 20
```
Do the two statements always compute the same value? If not, when do the values differ?

- 4. Consider the following statements to compute a discounted price:
```
discountedPrice = originalPrice
if originalPrice > 100 :
    discountedPrice = originalPrice - 10
```
What is the discounted price if the original price is 95? 100? 105?

- 5. The variables fuelAmount and fuelCapacity hold the actual amount of fuel and the size of the fuel tank of a vehicle. If less than 10 percent is remaining in the tank, a status light should show a red color; otherwise it shows a green color. Simulate this process by printing out either “red” or “green”.
