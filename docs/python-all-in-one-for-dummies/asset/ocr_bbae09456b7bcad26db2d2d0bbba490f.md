Remember, you can indent any number of lines under the if, and those indented lines execute only if the condition proves true. If the condition proves false, none of the indented lines are executed. The un-indented code under the indented lines is always executed because it’s not dependent on the condition. Here is an example with four lines of code that execute only if the condition proves true:

```
total = 100
sales_tax_rate = 0.065
taxable = True
if taxable:
    print("Subtotal : ${total: .2f}")
    sales_tax = total * sales_tax_rate
    print("Sales Tax : ${sales_tax: .2f}")
    total = total + sales_tax
print("Total : ${total: .2f}")
```

You must spell True and False with an initial capital letter and the rest lowercase. If you type it any other way, Python won’t recognize it as a Boolean True or False and your code won’t run as expected.

Notice that in the if statement, we used

```
if taxable:
```

This code is perfectly okay because we made taxable a Boolean that can only be True or False. You may see other people type it as

```
if taxable == True:
```

This line is okay, too, and it won’t have any negative effect on the code. The == True is just unnecessary because, by itself, taxable is already either True or False.

Anyway, as you can see, we start off with a total variable, a sales_tax_rate variable, and a taxable variable. When taxable is True, all four lines under the if are executed, and you end up with the output shown in Figure 2-4.

When taxable is set to False, all the indented lines are skipped over, and the total shown is the original total without sales tax added, as shown in Figure 2-5.

The curly braces and .2f stuff in Figures 2-4 and 2-5 is just for formatting, as we discuss in Book 2, Chapter 1, and have nothing to do with the if logic of the code.