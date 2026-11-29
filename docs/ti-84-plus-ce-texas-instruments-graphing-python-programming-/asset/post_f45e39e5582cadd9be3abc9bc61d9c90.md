
![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_77_0.png)

The TI-84 can generate more than five thousand numbers. This is also effective in python where there is no upper limit to the number or size of numbers of integers that have no upper bound. However, in the TI world, it is not the most efficient because it stores each sum in the list. In the dice example, it is going to be about a 100 values in the list. If you try to go up to 200 lists and run the code, it gives you 200 numbers but with an error message – a runtime error which depicts that the list length is greater than 100. This means that from the python to the TI-84 or vice versa, you are only allowed to store a list of 100 elements or less.

```
from ti_system import *
from random import *
l=[]
for i in range(0):
... sum=randint(1,6)+randint(1,6)
... print(sum)
... l.append(sum)
store_list("1",l)
```

## Quadratic Formula App

For the Quadratic Formula App, some of the input you might need in Python is Input a, b and c. For the TI BASIC, Prompt is usually used in the place of Input.

For example, if you run the alpha > A, you would need to assign it a value. The test feature (2nd > math) will have lots of options to test it. For instance, the = is responsible for assigning a value, while the == is used in this case where an “if” statement is needed. In this example, the = value will be used.

The next step to take is to input the value from the user. When you input an information here in Python, it does not realize if the values will be numbers – this is where prompt/input is essential. You should inform the calculator if you want floats (for decimals) or integers (for non-decimals). To do this, hit the menu button > Type. Next, you are going to decide if your values (a, b and c) are going to be integers or float values. If integers are selected while the calculator is not prompted, it will truncate.

In the Type menu, select float. Next, go back to the menu options via the Fns... tab, select the I/O option and hit input ( ). As a quick prompt, you could possibly enter a. However, depending on the amount of typing you want and how descriptive you want the input to be, it might be useful to employ the use of the tool pad using the arrow keys. Enter the indented phrase “enter a”. Next, hit the Paste option. In addition, if you want to display something on the screen and you want it to be a bunch of characters; it has to be in single or double quotes. If you want to add a space before the a value is entered, you can do that by pressing alpha > 0.

Additionally, the line can be retyped, but you can take the easier route by using the copy and paste option. To do this, hit the Tools menu and copy the line by hitting Copy Line. Once it is copied, return to the Tools menu and hit Paste Line Below to paste the line. Next change or edit the values of the line to follow a, b and c. Next, run the code to ensure there are no errors.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_79_0.png)

Consequently, you would need a formula for storing, an import math statement, an “if” statement or a discriminant. Firstly, input the “if” statements. To do this, go to the menu options and hit Ctrl. Using discriminant you are going to have three options in this case –1, 2, or 0 real roots. Next, scroll down and select “if .. elif .. else”. Note that “elif” is the shortened hands for “else if”.

When writing these codes, you would notice that the colors change as the progression continues – three colors. The red color is used for math calculations; the green color is used for the string; and the blue color is used for the built-in functions.

Next, type in the discriminant. Before you type in your discriminant, it is pertinent to note that when you hit the square button on your calculator, Python does not use the carrot symbol (^) for squared, instead it uses (**2). The carrot symbol is not the same as the squaring function. If you use the carrot symbol, Python is going to run some bitwise operations.

Type in the discriminant: If b**2-4*a*c>0:

Note that if you put “a” and “c” together, Python will not realize that they are two separate variables. On the greater symbol can be inputted using the test button or via the alphabet keys as displayed (a A #). Next, print that there are two real zeros as shown below:

```
a=float(input("enter a "))
b=float(input("enter b "))
c=float(input("enter c "))

if b**2-4*a*c>0:
    print("two real roots",
elif :
    ...
else:
    ...
```

Next, print the elif statement. You can retype the print codes, or use the copy and paste line followed by the usual editing. In addition to the print, you can decide to change variables to value: one to 1 for example. Next, print the else statement; as shown below:

```
a=float(input("enter a "))
b=float(input("enter b "))
c=float(input("enter c "))

if b**2-4*a*c>0:
    print("two real roots")
elif :
    print("1 real root")
else:
    print("2 imaginary roots")
```

Finally, move to run the codes. If there is an error with your codes, python will reveal an error message. In most cases, you will be met with the Syntax Error message, stating that you have entered an invalid syntax.

To correct this, go back to the editor. In the image above, notice that the formula was not typed in the elif and else statement. Additionally, if you hit = in your statement it is going to assign the value 0 to that expression which inadvertently may not work out. In your if statements, you should use == which will verify if they are equivalent or their programming values equals an equivalent of the same verbiage. These are often common errors that occur due to haste. Ensure you correct the syntax error.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_81_0.png)

Additionally, if you want to run the codes into a loop similar to that of the dice program, scroll the menu options > Ctrl and add a “for” statement. You can run the loop as much as you want – 5 times in the illustration given. Next, ensure that the statement is indented. Go to Tools > Indent.

There are a host of things you can do with the quadratic formula using Python. This could be taken up a notch with use of functions. For instance, you could have them typed in and not have to deal with the prompts.

## Programming Exponents

To work with exponents in python programming, the first step to take is to press the **prgm** button. The programming window pops up and you have the choice to program in TI-Basic or Python. Press the **Python App**. On the bottom of the screen are options you have. These options correspond with the graph keys on the TI-84 Plus CE calculator.

Create a new program by pressing **New** (the **zoom** button). When the window pops up, name it **Exponent** – press the **alpha** button to initiate the letters. Note that the name of your program can only be 8 characters long and should not begin with a number. Press **Ok** (with the **graph** button).

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_82_0.png)

To begin with the program, the first line of code is to import the math module so that you can use the math operators in python. Go to functions by pressing the y= button, move over to the **Modul** tab by pressing the right arrow key. Next, press **1** for math and select **from math import \***. Once imported, go to the “a A #” tab by pressing the **window** button. This allows you to enter the different symbols into the program. Select a value by hovering the cursor over it and clicking **Select** with the **trace** button. In the editor, select x= and send to the editor by pressing **Paste** (with the **graph** key).

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_83_0.png)

In the next line of code, you would want to add the y=. Press the window button, select y= and paste into the program. Next, include z=x^y in the program. However, in program programming, this is substituted with **. Hence, the equation would be z=x**y. Using the window button, input the values in the program by pressing Paste. Next, press the enter button to go down to your next line of code.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_83_1.png)

You would want to get a result when you run the program, hence the next line of code will be print(z). To do this, go to functions (Fns...) by pressing
