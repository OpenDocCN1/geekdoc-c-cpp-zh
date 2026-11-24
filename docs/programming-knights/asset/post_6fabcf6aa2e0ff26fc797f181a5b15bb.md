
The basic syntax for this type of situation is as follows:

```
if <Boolean Expression>:
    stmt1a
    stmt2a
    ...
    stmtna
else:
    stmt1b
    stmt2b
    ...
    stmtmb
stmtA
```

The basic flow of control here is that we first evaluate the Boolean expression. If it's true, we complete statements stmt1a through stmtna and then continue to stmtA. Alternatively, if the Boolean expression is false, skip stmt1a through stmtna, but do execute statements stmt1b through stmtmb, and then continue to stmtA.

Let's take a look at a couple examples that utilize this component of the if statement.

## Work Example

Consider a job with flexible hours where you must spend a certain number of hours a week. During the week if you've exceeded that number, let's say you have to take the excess hours as vacation in future weeks. Alternatively, if you haven't exceeded that number, you'll have to work the remainder of the hours. In this program, we will ask the user to enter the number of hours they are supposed to work a week and how many she's worked thus far. Then, our program will print the appropriate output, asking the user to either work more hours, or take vacation.

```
# Arup Guha
# 7/2/2012
# Example of a Basic if-else statement - determines if you need to
# work more or if you need to take vacation time.

def main():
    work_week = int(input("How many hours are you supposed to work?\n"))
    this_week = int(input("How many hours have you worked this week?\n"))

    # You've worked enough!
    if this_week > work_week:
        print("You must take", this_week-work_week,"hours of vacation.")
    # Need to put in some more hours!!!
    else:
        print("You must still work",work_week-this_week,"hours this week.")

main()
```

Now, in the case that the Boolean expression is true, we print out the vacation hours. Alternatively, we print out the hours left to work. Incidentally, what happens if you've worked the exact correct number of hours?

## Quadratic Equation Example

A common formula taught in Algebra I is the quadratic formula. However, sometimes this formula leads to "impossible" roots, which we later learn are "complex." In this program, given the coefficients of a quadratic equation from the user, if the roots are real, we will print them out. If they are not, we'll print out an error message.

The quadratic formula is as follows: \(x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}\). This equation has two real roots so long as what is under the square root sign is non-negative. This leads to the following program:

```
# Arup Guha
# 7/2/2012
# Quadratic Equation Solver

def main():
    # Get user input.
    a = float(input("Please enter a from your quadratic equation.\n"))
    b = float(input("Please enter b from your quadratic equation.\n"))
    c = float(input("Please enter c from your quadratic equation.\n"))

    # Calculate the discriminant.
    disc = b**2 - 4*a*c

    # Deal with real roots.
    if disc >= 0:
        x1 = (-b + disc**.5)/(2*a)
        x2 = (-b - disc**.5)/(2*a)

        print("Your roots are ",x1," and ",x2,".", sep="")

    # Error message for complex roots.
    else:
        print("Sorry, your roots are complex.")

main()
```

What gets printed if b^2-4ac is equal to 0?

## elif clause

In the work week example, if the user worked the exact correct number of hours,
our program would print the following message:

You must still work 0 hours this week.

While this is technically accurate, the tone of this message is a bit misleading. It
would be nice if we had a third “option” to print out in this special equal case.

Luckily, python gives us the facility to check for 3 or even more different
options and choose at most one of them. This is through the elif branch of the if
statement. elif is short for “else if”. The general syntax of an if statement with one of
these branches is as follows:

```
if <Boolean Expression 1>:
    stmt1a
    ...
    stmt1n
elif <Boolean Expression 2>:
    stmt1b
    ...
    stmt1m
else:
    stmt1c
    ...
    stmt1p
stmtX
```

This works as follows: We first check the first Boolean expression. If it’s true, we do stmt1a through stmt1n, and then skip to stmtX. Alternatively, if this is false, we then check the second Boolean expression. If it’s true, then we execute stmt1b through stmt1m and then skip to stmtX. Finally, if the second Boolean expression is also false, we go to the else clause and execute statements stmt1c through stmt1p and then move onto stmtX.

Thus, we can edit the if statement in our work program as follows:

```
# You've worked enough!
if this_week > work_week:
    print("You must take",this_week-work_week,"hours of vacation.")
# Correct hours worked
elif this_week == work_week:
    print("Perfect, you're done for work for the week!")
# Need to put in some more hours!!
else:
    print("You must still work",work_week-this_week,"hours this week.")
```

## Grade Example

A very common example given to illustrate an if statement with several clauses is a program that prints out the grade a student should get based on the percentage they earned in a class. In this example, we’ll use the typical A (90-100), B (80-89), C(70-79), D(60-69) and F (0-59) breakdown.

```
def main():
    perc = int(input("What is your percentage in class?\n"))
    if perc >= 90:
        print("You got an A!")
    elif perc >= 80:
        print("You got a B!")
    elif perc >= 70:
        print("You got a C.")
    elif perc >= 60:
        print("You got a D.")
    else:
        print("Sorry, you got a F.")
main()
```

Notice that we only need to check one condition for each letter grade since the order in which they are checked. All grades 90 or higher are “caught” by the first clause, so if the second clause (elif perc >= 80) is ever evaluated, then we know that perc must be less than 90. Thus, if this boolean expression is true, it follows that perc is in greater than or equal to 80 AND less than 90. Continuing this logic, each of the first four clauses properly maps to its corresponding letter ranges. The only way the else clause executes is if perc is less than 60.

To note that the order here is important, consider what would happen with the following if statement:

```
if perc >= 70:
    print("You got an C.")
elif perc >= 90:
    print("You got a A!")
elif perc >= 80:
    print("You got a B!")
elif perc >= 60:
    print("You got a D.")
else:
    print("Sorry, you got a F.")
```

What would this code segment print out if perc equals 95 right before it? Or 83? Will this code segment ever print out “A” or “B”?

## Use of Boolean Variables

In addition to checking simple relationships between arithmetic expressions for truth, we can use variables that simply equal True or False to control our if statements. Consider a situation where you students are eligible for a scholarship if they either have a GPA of at least 3.5 or have an SAT score of at least 1800 (out of 2400). One way to solve the problem would be as follows:

```
def main():
    eligible = False
    gpa = float(input("What is your GPA?\n"))
    sat = int(input("What is your SAT score?\n"))
    if gpa >= 3.5:
        eligible = True
    if sat >= 1800:
        eligible = True

    if eligible:
        print("You are eligible for the scholarship.")
    else:
        print("Sorry, you aren't eligible for the scholarship.")

main()
```

Our strategy here is to initialize our Boolean variable eligible to False, indicating that the user isn't currently eligible for the scholarship. In python, we indicate the literal value of false with the word False with the first letter capitalized. The value isn't a string, so no quotes appear around it. Similarly, the literal value true is indicated with the first letter of the word being capital.

Once we read the user input, there are two ways in which the user can become eligible for the scholarship. We check both using separate if statements, and in both cases, change our variable eligible to True. If neither of these statements trigger, then the user is not eligible for the scholarship. Note that the two if statements may be written as a single if-elif statement and still work properly. (As previously mentioned, almost always, there is more than one method to solve a problem correctly.)

## Complex Boolean Expressions

Some may look at the previous example and complain that having to use two separate if statements seems inefficient. A natural followup question would be: can we check multiple conditions in a single Boolean expression? Python (and most other programming languages) allows this. In particular, we can evaluate the result of checking two Boolean conditions in two ways:

- the "and" of two Boolean expressions
- the "or" of two Boolean expressions

The following two tables (often called truth tables) illustrate the meaning of "and" and "or", which correspond naturally to their English meanings:

| Operand #1 | Operand #2 | Result (or) |
| :--- | :--- | :--- |
| False | False | False |
| False | True | True |
| True | False | True |
| True | True | True |
