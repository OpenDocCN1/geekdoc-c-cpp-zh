# Ternary operations

If ... then ... else operations are very common, and many programming languages offer a shorthand syntax for creating them. They're usually called ternary operators but the Python documentation often refers to them as conditional expressions. They serve exactly the same purpose as if ... else. So there is nothing new being added here. It's just an alternative syntax with few words. The basic blueprint is

```
value_if_true if condition else value_if_false
```

The condition must be an expression that results in True or False. If the condition proves True, the operator returns the value expressed as value_if_true. If the condition proves False, then the expression returns the value expressed in value_if_false.

As a working example, take a look at the following code. Notice how the sales_tax_rate variable gets a value of either 0.065 or 0.

```
product = "Plushie"
unit_price = 4.99
taxable = False
# Sales tax rate value depends on taxable status
sales_tax_rate = 0.065 if taxable else 0
print(sales_tax_rate)
```

The line that sets the sales tax rate will set it to 0.065 if the current item is taxable (that is, if the taxable variable contains the value True). Otherwise, sales_tax_rate gets set to False. So in practice, it's exactly the same as the code below. It just uses fewer words and makes the code a little smaller. Here's the exact same logic using if ... else in Python

```
product = "Plushie"
unit_price = 4.99
taxable = False
# Sales tax rate value depends on taxable status
if taxable:
    sales_tax_rate = 0.065
else:
    sales_tax_rate = 0
print(sales_tax_rate)
```