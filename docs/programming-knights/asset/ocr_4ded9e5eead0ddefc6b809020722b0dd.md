```
# You've worked enough!
if this_week > work_week:
    print("You must take", this_week-work_week,"hours of
vacation.")
# Need to put in some more hours!!!
else:
    print("You must still work",work_week-this_week,"hours this
week.")

main()
```

Now, in the case that the Boolean expression is true, we print out the vacation hours. Alternatively, we print out the hours left to work. Incidentally, what happens if you've worked the exact correct number of hours?

# Quadratic Equation Example

A common formula taught in Algebra I is the quadratic formula. However, sometimes this formula leads to "impossible" roots, which we later learn are "complex." In this program, given the coefficients of a quadratic equation from the user, if the roots are real, we will print them out. If they are not, we'll print out an error message.

The quadratic formula is as follows: \(x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}\). This equation has two real roots so long as what is under the square root sign is non-negative. This leads to the following program:

```
# Arup Guha
# 7/2/2012
# Quadratic Equation Solver

def main():
    # Get user input.
    a = float(input("Please enter a from your quadratic
equation.\n"))
    b = float(input("Please enter b from your quadratic
equation.\n"))
    c = float(input("Please enter c from your quadratic
equation.\n"))

    # Calculate the discriminant.
    disc = b*b2 - 4*a*c
```