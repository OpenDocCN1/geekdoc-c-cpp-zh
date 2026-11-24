
your username on its home page when you're logged in. Your name appears on the page because it's stored when you set up your account. Your name is then put into a variable when you log into your account, and the contents of that variable (your name) appear on the page in your web browser.

In your code, a variable is represented by a variable _name_ rather than a specific piece of information. Here is another way to think of it. Anytime you buy one or more of some product, the extended price is the unit price times the number of items you bought. In other words:

Extended Price = Quantity * Unit Price

You can consider Quantity and Unit Price to be variables because no matter what numbers you plug in for Quantity and Unit Price, you get the correct extended price. For example, if you buy three turtle doves for $1.00 apiece, your extended price is $3.00 (3 * $1.00). If you buy two dozen roses for $1.50 apiece, the extended price is $36 because 1.5 * 24 is 36.

## Creating valid variable names

In our explanation of variables, we used names like Quantity and Unit Price, and this is fine for a general example. In Python, you can also make up your own variable names, but they must conform to the following rules to be recognized as variable names:

- The variable name must start with a letter or an underscore (_).
- After the first character, you can use only letters, numbers, or underscores.
- Variable names are case sensitive, so after you make up a name, any reference to that variable must use the same uppercase and lowercase letters.
- Variable names cannot be enclosed in, or contain, single or double quotation marks.
- The variable name cannot be the same as a Python keyword.
- PEP 8 style conventions recommend that you use only lowercase letters in variable names and use an underscore to separate multiple words.

> PEP 8, which we mention in previous chapters, is a style guide for writing code, rather than strict must-follow rules. So you often see variable names that don't conform to that last style. _Camel case_ formatting — where the first letter is lowercase and new words are capitalized — is common, even in Python; you may, for example, see something like extendedPrice or unitPrice.

Experienced Python purists sometimes get a disgusted look on their face when they see names like these in your code. They would prefer that you stick with the PEP 8 style guidelines, which recommend using `extended_price` and `unit_price` as your variable names, on the grounds that the PEP 8 syntax is more readable for human programmers.

## Creating variables in code

To create a variable, you use the following syntax (order of things):

```
variablename = value
```

where `variablename` is the name you make up. You can use `x` or `y`, as people often do in math, but in larger programs, it’s a good idea to give your variables more meaningful names, such as `quantity` or `unit_price` or `sales_tax` or `user_name`, so that you can remember what you’re storing in the variable.

The `value` is whatever you want to store in the variable. It can be a number, a string, or a Boolean `True` or `False` value or result of a calculation.

The `=` sign is the **assignment operator** and is so named because it assigns the value (on the right) to the variable (on the left). For example, in the following:

```
x = 10
```

we are storing the number `10` in a variable named `x`. In other words, we’re assigning the value `10` to the `x` variable.

And here:

```
user_name = "Alan"
```

we’re putting the string `Alan` in a variable named `username`.

## Manipulating variables

Much of computer programming revolves around storing values in variables and manipulating that information with operators. Following are some simple examples to help you get the hang of it. If you still have VS Code open with that one comment displayed, follow these steps in the VS Code editor:

- 1. Under the line that reads `# This is a Python comment in my first Python app...`, **type this comment and press Enter**:

```
# This variable contains an integer
```

- 2. Type the following (don't forget to put a space before and after the = sign) and press Enter:

```
quantity = 10
```

- 3. Type the following and press Enter:

```
# This variable contains a float
```

- 4. Type the following (don't type a dollar sign!) and press Enter:

```
unit_price = 1.99
```

- 5. Type the following and press Enter:

```
# This variable contains the result of multiplying quantity times unit_price
```

- 6. Type the following (with spaces around the operators) and press Enter:

```
extended_price = quantity * unit_price
```

- 7. Type the following and press Enter:

```
# Show the results
```

- 8. Finally, type this and press Enter:

```
print(extended_price)
```

Your Python app creates some variables, stores some values in them, and calculates a new value, extended_price, based on the contents of the quantity and unit_price variables. The last line displays the contents of the extended_price variable on the screen. Remember, the comments don’t do anything in the program as it’s running. The comments are just notes to yourself about what’s going on in the program.

If you have GitHub Copilot running, it may anticipate what you’re going to type and show it in a muted gray color. To accept what Copilot wrote, just press the Tab key (no need for retyping).

Figure 4-3 shows how things should look now. If you made any errors, you may see some wavy lines near errors or stylistic suggestions, such as an extra space or an omitted Enter at the end of a line. When typing code, you must be accurate.

You can't type something that looks sort of like what you were supposed to type. When texting to humans, you can make all kinds of typographical errors, and your human recipient can usually figure out what you meant based on the context of the message. But computers don't have eyes or brains or a concept of context, so they will generally just not work properly if your code has errors.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_78_0.png)

FIGURE 4-3: Your First Python app typed into VS Code.

In other words, if the code is wrong, it won't work when you run it. It's as simple as that — no exceptions.

## Saving your work

Typing code is like typing other documents on a computer. If you don't save your work, you may not have it the next time you sit down at your computer and go looking for it. So if you haven't enabled Auto Save on the File menu, as discussed in Chapter 2 of this minibook, choose File ➞ Save.

## Running your Python app in VS Code

Now you can run the app and see if it works. An easy way to do that is to right-click the hello.py filename in the Explorer pane and choose Run Python File in Terminal, as shown in Figure 4-4.

If your code is typed correctly, you should see the result, 19.9, in the Terminal pane, as shown in Figure 4-5. The result is the output from print(extended_price) in the code, and it's 19.9 because the quantity (10) times the unit price (1.99) is 19.9.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_79_0.png)

FIGURE 4-4: Right-click a .py file and choose Run Python File in Terminal.

FIGURE 4-5: The 19.9 is the output from print (extended_price) in the code.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_79_1.png)

Suppose your app must calculate the total cost of 14 items that each cost $26.99. Can you think of how to make that happen? You certainly wouldn't need to write a whole new app. Instead, in the code you're working with now, change the value of the quantity variable from 10 to 14. Change the value of the unit_price variable to 26.99 (remember, no dollar signs in your number). Here's how the code looks with those changes:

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
