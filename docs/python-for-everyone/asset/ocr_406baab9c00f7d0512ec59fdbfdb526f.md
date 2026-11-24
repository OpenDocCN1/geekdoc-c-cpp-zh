# # Special Topic 8.4 User Modules

![](bbox=[0.09, 0.14, 0.2, 0.23])

When you write small programs, you can place all of your code into a single source file. When your programs get larger or you work in a team, that situation changes. You will want to structure your code by splitting it into separate source files.

There are two reasons why this split becomes necessary. First, large programs can consist of hundreds of functions that become difficult to manage and debug if they are all in one source file. By distributing the functions over several source files and grouping related functions together, it becomes easier to test and debug the various functions. The second reason becomes apparent when you work with other programmers in a team. It would be very difficult for multiple programmers to edit a single source file simultaneously. Therefore, the program code is broken up so that each programmer is solely responsible for a separate set of files.

Large Python programs typically consist of a **driver module** and one or more supplemental modules. The driver module contains the `main` function or the first executable statement if no `main` function is used. The supplemental modules contain supporting functions and constant variables.

> The code of complex programs is distributed over multiple files.

For example, we can split up the program of Section 8.3.2 into two modules, the `tabular_data.py` module contains functions for reading the data from a file and printing a dictionary of lists with row and column totals. The `salesreport.py` module is the driver (or main) module that contains the `main` function. By splitting the program into two modules, the functions in the `tabular_data.py` program can be reused in another program that needs to process named lists of numbers.

To call a function or use a constant variable that is defined in a user module, you can first import the module in the same way that you imported a standard library module:

```
```
from tabular_data import readData, printReport
```
```

However, if a module defines many functions, it is easier to use the form

```
```
import tabular_data
```
```

With this form, you must prepend the name of the module to the function name:

```
```
tabular_data.printReport(salesData)
```
```

We provide the two modules in the book's companion code. To run the program, you execute the driver module either from the command line

```
```
python salesreport.py
```
```

or using your integrated development environment.

# ## WORKED EXAMPLE 8.3 Pie Charts

![](bbox=[0.07, 0.73, 0.2, 0.8])

Pie charts are commonly used to graphically illustrate the distribution of data among various categories. The circular pie is divided into slices with each slice's size representing a proportion of the whole. A brief description of the category and the proportion of each slice is commonly shown as part of the chart, often as a legend that maps the information to a specific slice using the slice color.

**Problem Statement** Design and implement a program that draws a pie chart and its corresponding legend illustrating the distribution of an individual's investments among several categories.

![](bbox=[0.7, 0.72, 0.88, 0.85])

+   - Small Cap (10%)
+   - Mid Cap (17%)
+   - Large Cap (40%)
+   - Other (12%)
+   - Cash (12%)