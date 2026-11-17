You can experiment with how **TraditionalForm** looks for various outputs by opening the Preferences menu, going to the **Evaluation** tab and choosing **TraditionalForm** as the setting for **Format type of new output cells**. The output cells in this book are formatted as **StandardForm** unless **TraditionalForm** is explicitly invoked, so if you do change this preference setting to try a few inputs, make sure to toggle back to **StandardForm** before proceeding.

# Defining Variables

When working in Mathematica, it is common for calculations to build on one another and to use results from those calculations in subsequent calculations. For example, the simple calculation (10 + 20 – 15) might be a part of a larger calculation where that quantity is used as an exponent.

```
2^(10+20-15) + 3^(10+20-15) + 4^(10+20-15)
```

1088123499

To avoid repetition or retyping each instance of (10 + 20 – 15) above, this value can be computed, stored in a variable and then referenced when needed. This can save time and also create more readable code by focusing on general forms instead of specific cases.

In the Wolfram Language, the equal sign is used to assign values to variables. In order to make an assignment, the assignment must be typed in an input cell and then evaluated. Evaluating the following command will assign the value 10 to the symbol x.

```
x = 10
```

10

Now whenever the symbol x is encountered in a command, Mathematica will automatically substitute the value 10 in its place.

```
2^x
```

1024

Note that the double equal sign is a completely different convention and tests equality. The following example can be interpreted as asking if 10 and 5 are equivalent and will give