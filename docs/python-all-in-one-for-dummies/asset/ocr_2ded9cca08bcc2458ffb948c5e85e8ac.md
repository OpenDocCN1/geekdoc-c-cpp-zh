![](bbox=[0.25, 0.07, 0.66, 0.45])

FIGURE 4.4: Right-click a .py file and choose Run Python File in Terminal.

FIGURE 4.5: The 19.9 is the output from print (extended_price) in the code.

![](bbox=[0.25, 0.48, 0.57, 0.6])

Suppose your app must calculate the total cost of 14 items that each cost $26.99. Can you think of how to make that happen? You certainly wouldn't need to write a whole new app. Instead, in the code you're working with now, change the value of the quantity variable from 10 to 14. Change the value of the unitprice variable to 26.99 (remember, no dollar signs in your number). Here's how the code looks with those changes:

```
```
# This is a Python comment in my first Python app.
# This variable contains an integer
quantity = 14

# This variable contains a float
unit_price = 26.99

# This variable contains the result of multiplying quantity times unit_price
extended_price = quantity * unit_price

# Show some results on the screen.
print(extended_price)
```
```