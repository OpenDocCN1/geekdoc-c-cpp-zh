```
Enter bill value (1 = $1 bill, 5 = $5 bill, etc.): 5
Enter item price in pennies: 225
Dollar coins: 2
Quarters: 3
```

# WORKED EXAMPLE 2.2 Computing the Cost of Stamps

![](bbox=[0.1, 0.25, 0.23, 0.32])

# Problem Statement

Simulate a postage stamp vending machine. A customer inserts dollar bills into the vending machine and then pushes a “purchase” button. The vending machine gives out as many first-class stamps as the customer paid for, and returns the change in penny (one-cent) stamps. A first-class stamp cost 44 cents at the time this book was written.

# Step 1

Understand the problem: What are the inputs? What are the desired outputs?
In this problem, there is one input:
• The amount of money the customer inserts
There are two desired outputs:
• The number of first-class stamps the machine returns
• The number of penny stamps the machine returns

# Step 2

Work out examples by hand.
Let’s assume that a first-class stamp costs 44 cents and the customer inserts $1.00. That’s enough for two stamps (88 cents) but not enough for three stamps ($1.32). Therefore, the machine returns two first-class stamps and 12 penny stamps.

# Step 3

Write pseudocode for computing the answers.
Given an amount of money and the price of a first-class stamp, how can you compute how many first-class stamps can be purchased with the money? Clearly, the answer is related to the quotient

![](bbox=[0.5, 0.635, 0.7, 0.665])

For example, suppose the customer paid $1.00. Use a pocket calculator to compute the quotient: $1.00/$0.44 = 2.27.
How do you get “2 stamps” out of 2.27? It’s the quotient without the fractional part. In Python, this is easy to compute if both arguments are integers. Therefore, let’s switch our computation to pennies. Then we have
number of first-class stamps = 100 / 44 (without remainder)
What if the user inputs two dollars? Then the numerator becomes 200. What if the price of a stamp goes up? A more general equation is
number of first-class stamps = 100 x dollars / price of first-class stamps in cents (without remainder)
How about the change? Here is one way of computing it. When the customer gets the stamps, the change is the customer payment, reduced by the value of the stamps purchased. In our example, the change is 12 cents—the difference between 100 and 2 · 44. Here is the general formula:
change = 100 x dollars – number of first-class stamps x price of first-class stamp