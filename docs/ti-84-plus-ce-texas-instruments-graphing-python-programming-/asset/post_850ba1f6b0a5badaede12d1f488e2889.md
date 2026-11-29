
Notice that the “for loop” is indented an extra two spaces, so the function is defined as two spaces indented. The “for loop” is also indented two more spaces but you would want to back out of the “for loop” so you can use the return statement for the function. Delete two of the dummy spaces in the last line and invoke the return statement from the dummy menu. Press the functions key and on the function menu, select return and press alpha > s.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_91_0.png)

When you hit the Run key, you would notice that nothing happens in the shell. This is because the operation was defined as a function but was not executed. Next, press the vars button and you will see the function heads( ) is listed on the screen. This is the only variable or function that is defined. When you press the enter key to select that function, and put in 10 as the argument of the function and press the enter key, you will get an error message as shown below.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_91_1.png)

Once the error message appears, do not let it discourage you. Error messages are common in programming and it is up to you to decipher what they mean. For this example, the error message is: NameError: local variable referenced before assignment. Furthermore, it shows that the error occurred on line 6. Go back to the editor, and review the line. To not confuse you, the line you are currently in, is indicated at the top of the screen. The error in this case is that the value for s was not initialized. To correct this, locate the function and allow s to start out as 0.

```
# Random Simulation
from random import *
def heads(n):
    s=0
    for i in range(n):
        s=s+randint(0,1)
    return s
```

Next, run the program again and press the vars key to find the function. Select heads and input 10. Out of 10 tosses, you will get 2 heads. To rerun this program, press the up arrow key and try a different number (In this case, change from 10 to 100). Toss the coin 100 times and press the enter key. The result will be 51 heads. If you toss the coin 1000 times, you will get 494 heads. If you toss the coin a million times, you will get 500722 heads. To show how efficient this is, you will notice that it takes about a second to generate a million coin tosses and count the number of heads. The reason this program works so fast is that it performs a “for loop” and accumulates the random integers that are 0s or 1s. This allows it to count the number of heads and tails – since the probability is the same.

```
>>> # Running HEADS
>>> from HEADS import *
>>> heads(10)
2
>>> heads(100)
51
>>> heads(1000)
494
>>> heads(1000000)
500722
>>> |
```

The idea of defining a function and returning a value is a powerful tool for python. You can write more functions in this program by starting over at the beginning. Press the functions key, define another function (dice for example). Use a return statement by hitting the functions key, select return and use a random number from 1 – 6. Next, hit the math key or the modules that are available and select random > randint (min,max), and type 1 and 6 as the min and max respectively.

When you run the program and press the vars key, you will get two functions defined: dice and heads - each one has its own peculiar role. If you select dice - without any argument in the function - and press enter, it produces the value of 2. If you hit the up arrow and rerun it, it will generate a random number from 1 – 6. With this program, you can build a dice simulation around this simple function.

```
>>> # Running HEADS
>>> from HEADS import *
>>> dice()
2
>>> dice()
5
>>> dice()
3
>>> dice()
5
>>> |
```

## CHAPTER FIVE
### BUILT-IN APPLICATIONS

### Cabri Jr. App

The Cabri Jr. App allows you to draw, transform, manipulate, measure, name and erase all your geometrical constructions, as many times as you want. With the app, you can transfer your Cabri Jr figure files from your calculator into your computer and export your Cabri Geometry II Plus figure files from your computer to your calculator. Cabri Jr is preloaded in graphing calculators such as the TI-84 Plus CE Graphing Calculator.

### Using the app

To use the app, select **Cabri Jr** from one of the apps in the app menu. The F1 menu shows on the screen after you start Cabri Jr. Only the F1 menu appears if the calculator has never utilized the app before, or if you started a new file the previous time you used the calculator but exited before finishing it. If the F1 menu appears, press **enter**.

Press **2nd > mode** or **y= > 8** to exit Cabri Jr. from the F1 menu. Your work will appear on the screen as you leave it the next time you launch Cabri Jr.

### CellSheet App

With the TI-84 Plus graphing calculator having incredible power, the CellSheet application comes in as one of the apps that syncs the capabilities of spreadsheet with that of the graphing calculator. An advantage of the CellSheet app on the TI-84 is that it can be beneficial to students involved in other subjects excluding math or arithmetic. Subjects like science, business, social studies, can benefit from the CellSheet application.

The CellSheet app allows you to work with formulas, variables, functions, integers, numbers, text and numeric strings. There are about 999 rows and 26 columns in each spreadsheet. Only the amount of RAM on your TI-84 Plus calculator limits the quantity of data you can input. However, because the TI-84 Plus CE has a higher operating system, you can optimize the performance of the application on the calculator and use it without a hitch.

### Using the CellSheet App

The CellSheet app, when launched, has a built-in help App that gives you basic instructions on how to use it. When you launch the application (by pressing the apps button > CellSheet), the help screen appears automatically. From the main spreadsheet screen, select Menu by pressing the graph key, then Help. To return to the main spreadsheet screen, press any key to exit the help screen.

To kick-start the application, select CellSheet after pressing the graph key. Once this is done, the information screen appears on the screen. To continue, press any key. The help screen for CellSheet appears. You can quit the app by pressing the 2nd key from the spreadsheet screen. Select the CellSheet Menu and hit Quit CellSheet.

- To input a value in a cell, press enter after adding the value. For numeric string or text, hit alpha and enter the text. Press the enter key once you are done.
- The CellSheet app also allows you to create a formula. To do this press the sto key or + and enter the intended formula. Press enter to affirm the formula.
- Variables can also be utilized in a spreadsheet. From the calculator's Home screen, store a value to a variable. Next, launch the application and open the spreadsheet file. Place the cursor in a cell and type the variable in that cell. Ensure that you do not use quotation marks for the variable and press enter. Once this is done, the value of the variable will appear in the cell.
- To navigate the spreadsheet with ease, press alpha > down arrow key to page down by 6 rows, and the up arrow key to page up by 6 rows. To jump to a specific cell, select Menu, select Edit > Go To Cell, and then enter the cell address.
- CellSheet also allows you to switch between the spreadsheet and a graph. To do this, press Menu > Charts and select the chart you want displayed. Press 2nd > mode (quit) to go back to the spreadsheet.
- Insert a new row by pressing the left arrow key as required to select a row. To insert a row above the selected row, hit 2nd > del (ins). In the same vein, insert a new column by pressing the up arrow key as required to select the column. To insert a column to the left of the selected column, press 2nd > del (ins).

### Inequality Graphing App

The Inequality Graphing App adds new functionality for graphing equations and inequalities and analyzing their relationships. With the app, you can enter inequalities with the use of relation symbols, graph them and shade their intersection.
