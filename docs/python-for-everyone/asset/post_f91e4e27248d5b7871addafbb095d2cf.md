
The Richter scale is a measurement of the strength of an earthquake. Every step in the scale, for example from 6.0 to 7.0, signifies a tenfold increase in the strength of the quake.

In this case, there are five branches: one each for the four descriptions of damage, and one for no destruction. Figure 4 shows the flowchart for this multiple-branch statement.

You could use multiple if statements to implement multiple alternatives, like this:

```
if richter > 8.0 :
    print("Most structures fall")
else :
    if richter > 7.0 :
        print("Many buildings destroyed")
    else :
        if richter > 6.0 :
            print("Many buildings considerably damaged, some collapse")
        else :
            if richter > 4.5 :
                print("Damage to poorly constructed buildings")
            else :
                print("No destruction of buildings")
```

but this becomes difficult to read and, as the number of branches increases, the code begins to shift further and further to the right due to the required indentation. Python provides the special construct elif for creating if statements containing multiple branches. Using the elif statement, the above code segment can be rewritten as

```
if richter > 8.0 :
    print("Most structures fall")
elif richter > 7.0 :
    print("Many buildings destroyed")
elif richter > 6.0 :
    print("Many buildings considerably damaged, some collapse")
elif richter > 4.5 :
    print("Damage to poorly constructed buildings")
else :
    print("No destruction of buildings")
```

As soon as one of the four tests succeeds, the effect is displayed, and no further tests are attempted. If none of the four cases applies, the final else clause applies, and a default message is printed.

Here you must sort the conditions and test against the largest cutoff first.

Suppose we reverse the order of tests:

```
if richter > 4.5 : # Tests in wrong order
    print("Damage to poorly constructed buildings")
elif richter > 6.0 :
    print("Many buildings considerably damaged, some collapse")
elif richter > 7.0 :
    print("Many buildings destroyed")
elif richter > 8.0 :
    print("Most structures fall")
```

This does not work. Suppose the value of richter is 7.1. That value is at least 4.5, matching the first case. The other tests will never be attempted.

The remedy is to test the more specific conditions first. Here, the condition richter > 8.0 is more specific than the condition richter > 7.0, and the condition richter > 4.5 is more general (that is, fulfilled by more values) than either of the first two.

When using multiple if statements, test general conditions after more specific conditions.

## Figure 4
Multiple Alternatives

![](img/750b92790cdabe8df976962ba8bc905d_134_0.png)

In this example, it is also important that we use an if/elif sequence, not just multiple independent if statements. Consider this sequence of independent tests.

```
if (richter > 8.0) : # Didn't use else
    print("Most structures fall")
elif richter > 7.0 :
    print("Many buildings destroyed")
elif richter > 6.0 :
    print("Many buildings considerably damaged, some collapse")
elif richter > 4.5 :
    print("Damage to poorly constructed buildings")
```

Now the alternatives are no longer exclusive. If richter is 7.1, then the last three tests all match, and three messages are printed.

The complete program for printing the description of an earthquake given the Richter scale magnitude is provided below.

```
ch03/earthquake.py

##
# This program prints a description of an earthquake, given the Richter scale magnitude.
#
#
# Obtain the user input.
richter = float(input("Enter a magnitude on the Richter scale: "))
#
# Print the description.
if richter > 8.0 :
    print("Most structures fall")
elif richter > 7.0 :
    print("Many buildings destroyed")
elif richter > 6.0 :
    print("Many buildings considerably damaged, some collapse")
elif richter > 4.5 :
    print("Damage to poorly constructed buildings")
else :
    print("No destruction of buildings")
```

![](img/750b92790cdabe8df976962ba8bc905d_135_0.png)

- 16. In a game program, the scores of players A and B are stored in variables scoreA and scoreB. Assuming that the player with the larger score wins, write an if/elif sequence that prints out "A won", "B won", or "game tied".

- 17. Write a conditional statement with three branches that sets s to 1 if x is positive, to -1 if x is negative, and to 0 if x is zero.

- 18. How could you achieve the task of Self Check 17 with only two branches?

- 19. Beginners sometimes write statements such as the following:
  ```
  if price > 100 :
      discountedPrice = price - 20
  elif price < 100 :
      discountedPrice = price - 10
  ```
  Explain how this code can be improved.

- 20. Suppose the user enters -1 into the earthquake program. What is printed?

- 21. Suppose we want to have the earthquake program check whether the user entered a negative number. What branch would you add to the if statement, and where?

**Practice It** Now you can try these exercises at the end of the chapter: R3.22, P3.9, P3.34.

## 3.5 Problem Solving: Flowcharts

Flow charts are made up of elements for tasks, input/output, and decisions.

You have seen examples of flowcharts earlier in this chapter. A flowchart shows the structure of decisions and tasks that are required to solve a problem. When you have to solve a complex problem, it is a good idea to draw a flowchart to visualize the flow of control. The basic flowchart elements are shown in Figure 5.

## Figure 5 Flowchart Elements

![](img/750b92790cdabe8df976962ba8bc905d_136_0.png)

> Each branch of a decision can contain tasks and further decisions.

The basic idea is simple enough. Link tasks and input/output boxes in the sequence in which they should be executed. Whenever you need to make a decision, draw a diamond with two outcomes (see Figure 6).
Each branch can contain a sequence of tasks and even additional decisions. If there are multiple choices for a value, lay them out as in Figure 7.
There is one issue that you need to be aware of when writing flowcharts. Unconstrained branching and merging can lead to “spaghetti code”, a messy network of possible pathways through a program.
There is a simple rule for avoiding spaghetti code: Never point an arrow inside another branch.
To understand the rule, consider this example: Shipping costs are $5 inside the United States, except that to Hawaii and Alaska they are $10. International shipping costs are also $10.

> Never point an arrow inside another branch.

![](img/750b92790cdabe8df976962ba8bc905d_136_1.png)

## Figure 6 Flowchart with Two Outcomes

![](img/750b92790cdabe8df976962ba8bc905d_136_2.png)

## Figure 7 Flowchart with Multiple Choices

You might start out with a flowchart like the following:

![](img/750b92790cdabe8df976962ba8bc905d_137_0.png)

Now you may be tempted to reuse the “shipping cost = $10” task:

![](img/750b92790cdabe8df976962ba8bc905d_137_1.png)

Don’t do that! The red arrow points inside a different branch. Instead, add another task that sets the shipping cost to $10, like this:

![](img/750b92790cdabe8df976962ba8bc905d_137_2.png)

Not only do you avoid spaghetti code, but it is also a better design. In the future it may well happen that the cost for international shipments is different from that to Alaska and Hawaii.

![](img/750b92790cdabe8df976962ba8bc905d_138_0.png)

Flowcharts can be very useful for getting an intuitive understanding of the flow of an algorithm. However, they get large rather quickly when you add more details. At that point, it makes sense to switch from flowcharts to pseudocode.

The complete program computing the shipping costs is provided below.

## ch03/shipping.py

```
##
# A program to compute shipping costs.
#
# Obtain the user input.
country = input("Enter the country: ")
state = input("Enter the state or province: ")
# Compute the shipping cost.
shippingCost = 0.0
if country == "USA":
    if state == "AK" or state == "HI": # See Section 3.7 for the or operator
        shippingCost = 10.0
    else:
        shippingCost = 5.0
else :
    shippingCost = 10.0
# Print the results.
print("Shipping cost to %s, %s: $%.2f" % (state, country, shippingCost))
```

## Program Run

```
Enter the country: USA
Enter the state or province: VA
Shipping cost to VA, USA: $5.00
```

![](img/750b92790cdabe8df976962ba8bc905d_138_1.png)

- 22. Draw a flowchart for a program that reads a value temp and prints “Frozen” if it is less than zero.

- 23. What is wrong with the flowchart on the right?

- 24. How do you fix the flowchart of Self Check 23?

- 25. Draw a flowchart for a program that reads a value x. If it is less than zero, print “Error”. Otherwise, print its square root.

![](img/750b92790cdabe8df976962ba8bc905d_138_2.png)
