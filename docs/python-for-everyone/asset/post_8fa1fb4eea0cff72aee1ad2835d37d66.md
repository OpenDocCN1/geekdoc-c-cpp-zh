
### Common Error 3.1

![](img/750b92790cdabe8df976962ba8bc905d_119_0.png)

## Tabs

Block-structured code has the property that nested statements are indented by one or more levels:

```python
if totalSales > 100.0 :
    discount = totalSales * 0.05
    totalSales = totalSales - discount
    print("You received a discount of %.2f." % discount)
else :
    diff = 100.0 - totalSales
    if diff < 10.0 :
        print("If you were to purchase our item of the day you can receive a 5% discount.")
    else :
        print("You need to spend $%.2f more to receive a 5% discount." % diff)
```

Python requires block-structured code as part of its syntax. The alignment of statements within a Python program specifies which statements are part of a given statement block.

How do you move the cursor from the leftmost column to the appropriate indentation level? A perfectly reasonable strategy is to hit the space bar a sufficient number of times. With most editors, you can use the Tab key instead. A tab moves the cursor to the next indentation level. Some editors even have an option to fill in the tabs automatically.

While the Tab key is nice, some editors use tab characters for alignment, which is not so nice. Python is very picky as to how you align the statements within a statement block. All of the statements must be aligned with either blank spaces or tab characters, but not a mixture of the two. In addition, tab characters can lead to problems when you send your file to another person or a printer. There is no universal agreement on the width of a tab character, and some software will ignore tab characters altogether. It is therefore best to save your files with spaces instead of tabs. Most editors have a setting to automatically convert all tabs to spaces.

Look at the documentation of your development environment to find out how to activate this useful setting.

### Programming Tip 3.1

![](img/750b92790cdabe8df976962ba8bc905d_119_1.png)

### Avoid Duplication in Branches

Look to see whether you duplicate code in each branch. If so, move it out of the if statement. Here is an example of such duplication:

```python
if floor > 13 :
    actualFloor = floor - 1
    print("Actual floor:", actualFloor)
else :
    actualFloor = floor
    print("Actual floor:", actualFloor)
```

The output statement is exactly the same in both branches. This is not an error—the program will run correctly. However, you can simplify the program by moving the duplicated statement, like this:

```python
if floor > 13 :
    actualFloor = floor - 1
else :
    actualFloor = floor
print("Actual floor:", actualFloor)
```

Removing duplication is particularly important when programs are maintained for a long time. When there are two sets of statements with the same effect, it can easily happen that a programmer modifies one set but not the other.

## Conditional Expressions

![](img/750b92790cdabe8df976962ba8bc905d_120_0.png)

Python has a conditional operator of the form

```python
value1 if condition else value2
```

The value of that expression is either value1 if the condition is true or value2 if it is false. For example, we can compute the actual floor number as

```python
actualFloor = floor - 1 if floor > 13 else floor
```

which is equivalent to

```python
if floor > 13 :
    actualFloor = floor - 1
else :
    actualFloor = floor
```

Note that a conditional expression is a single statement that must be contained on a single line or continued to the next line (see Special Topic 2.3). Also note that a colon is not needed because a conditional expression is not a compound statement.

You can use a conditional expression anywhere that a value is expected, for example:

```python
print("Actual floor: ", floor - 1 if floor > 13 else floor)
```

We don't use the conditional expression in this book, but it is a convenient construct that you will find in some Python programs.

## 3.2 Relational Operators

Use relational operators (< > == <= >= !=) to compare numbers and strings.

In this section, you will learn how to compare numbers and strings in Python.

Every if statement contains a condition. In many cases, the condition involves comparing two values. For example, in the previous examples we tested floor > 13. The comparison > is called a relational operator. Python has six relational operators (see Table 1).

As you can see, only two Python relational operators (< and >) look as you would expect from the mathematical notation. Computer keyboards do not have keys for ≤, ≥, or ≠, but the >, <, and != operators are easy to remember because they look similar. The == operator is initially confusing to most newcomers to Python.

![](img/750b92790cdabe8df976962ba8bc905d_120_1.png)

In Python, you use a relational operator to check whether one value is greater than another.

### Table 1 Relational Operators

| Python | Math Notation | Description |
|---|---|---|
| > | > | Greater than |
| >= | ≥ | Greater than or equal |
| < | < | Less than |
| <= | ≤ | Less than or equal |
| == | = | Equal |
| != | ≠ | Not equal |

In Python, = already has a meaning, namely assignment. The == operator denotes equality testing:

```python
floor = 13 # Assign 13 to floor
if floor == 13 : # Test whether floor equals 13
```

You must remember to use == inside tests and to use = outside tests.

Strings can also be compared using Python's relational operators. For example, to test whether two strings are equal, use the == operator

```python
if name1 == name2 :
    print("The strings are identical.")
```

or to test if they are not equal, use the != operator

```python
if name1 != name2 :
    print("The strings are not identical.")
```

For two strings to be equal, they must be of the same length and contain the same sequence of characters:

![](img/750b92790cdabe8df976962ba8bc905d_121_0.png)

If even one character is different, the two strings will not be equal:

![](img/750b92790cdabe8df976962ba8bc905d_121_1.png)

The relational operators in Table 1 have a lower precedence than the arithmetic operators. That means you can write arithmetic expressions on either side of the relational operator without using parentheses. For example, in the expression

`floor - 1 < 13`

both sides (floor - 1 and 13) of the < operator are evaluated, and the results are compared. Appendix B shows a table of the Python operators and their precedences.

| Expression | Value | Comment |
|---|---|---|
| 3 < 4 | True | 3 is less than 4; <= tests for "less than or equal". |
| 3 <= 4 | Error | The "less than or equal" operator is <=, not =<. The "less than" symbol comes first. |
| 3 > 4 | False | > is the opposite of <=. |
| 4 < 4 | False | The left-hand side must be strictly smaller than the right-hand side. |
| 4 <= 4 | True | Both sides are equal; <= tests for "less than or equal". |
| 3 == 5 - 2 | True | == tests for equality. |
| 3 != 5 - 1 | True | != tests for inequality. It is true that 3 is not 5 - 1. |
| 3 == 6 / 2 | Error | Use == to test for equality. |
| 1.0 / 3.0 == 0.33333333 | False | Although the values are very close to one another, they are not exactly equal. See Common Error 3.2 on page 101. |
| "10" > 5 | Error | You cannot compare a string to a number. |

Table 2 summarizes how to compare values in Python. The following program demonstrates comparisons using logical expressions.

```python
##
# This program demonstrates comparisons of numbers and strings.
#

from math import sqrt
#
# Comparing integers
m = 2
n = 4

if m * m == n :
    print("2 times 2 is four.")

# Comparing floating-point numbers
x = sqrt(2)
y = 2.0

if x * x == y :
    print("sqrt(2) times sqrt(2) is 2")
else :
    print("sqrt(2) times sqrt(2) is not four but %.18f" % (x * x))

EPSILON = 1E-14
if abs(x * x - y) < EPSILON :
    print("sqrt(2) times sqrt(2) is approximately 2")

# Comparing strings
s = "120"
t = "20"

if s == t :
    comparison = "is the same as"
else :
    comparison = "is not the same as"

print("The string '%s' %s the string '%s'." % (s, comparison, t))

u = "1" + "t"
if s == u :
    comparison = "not "
else :
    comparison = ""

print("The strings '%s' and '%s' are %sidentical." % (s, u, comparison))
```

### Program Run

```
2 times 2 is four.
sqrt(2) times sqrt(2) is not four but 2.00000000000000044
sqrt(2) times sqrt(2) is approximately 2
The string '120' is not the same as the string '20'.
The strings '120' and '120' are identical.
```

![](img/750b92790cdabe8df976962ba8bc905d_123_0.png)

- 6. Which of the following conditions are true, provided a is 3 and b is 4?
  - a. a + 1 <= b
  - b. a + 1 >= b
  - c. a + 1 != b

- 7. Give the opposite of the condition
  floor > 13

- 8. What is the error in this statement?
  if scoreA = scoreB :
      print("Tie")

- 9. Supply a condition in this if statement to test whether the user entered a Y:
  userInput = input("Enter Y to quit.")
  if ... :
      print("Goodbye")

- 10. How do you test that a string userInput is the empty string?

- 11. Consider the two strings
  "This is a long string."
  "This is a 10ng string."
  Why are the two strings not equal?

## Practice It

Now you can try these exercises at the end of the chapter: R3.4, R3.7.
