
### Changing column headings

By default, Viewtable uses variable labels for column headings, or, if a variable does not have a label, the variable name is displayed. Sometimes you may want to see the actual variable names instead of the labels. To do this, click the Viewtable window to make it active, then select **View ▶ Column Names** from the menu bar. Here is the MODELS SAS data set showing the column (also called variable) names instead of the labels.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_39_0.png)

### Column options

If you right-click a column heading, several options will appear in the pop-up menu. You can control colors, fonts, and view the column attributes. You can choose to sort the data by the values in the column. If you are not in edit mode, then you are given the option of creating a new data set containing the sorted data. You can also hide or hold columns. If you choose to hide a column, the data will not be visible in the current Viewtable session. To unhide a column, select **Data ▶ Hide/Unhide** from the menu bar to open the Hide/Unhide window. In this window you can change the visibility of all columns. When you choose to hold a column, it and every column to the left of it will always be visible, even when you scroll to the right.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_39_1.png)

## 1.12 Viewing the Properties of Data Sets with SAS Explorer

The Properties window for a SAS data set contains some very useful information, such as the date and time the data set was created, the number of observations, all the variable names, and the attributes of the variables. The Properties window contains information similar to the output produced by the CONTENTS procedure described in section 2.21.

### Opening the Properties window

To open the Properties window, start by double-clicking the Libraries icon in the Explorer window and then double-clicking the library containing the SAS data set. SAS will display the contents of the library in the Explorer window. Right-click the icon for the data set, and select Properties from the pop-up menu. This opens the Properties window with the General tab on top. This figure shows what the Properties window looks like in the Microsoft Windows operating environment.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_40_0.png)

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_40_1.png)

### General tab

This window displays information about the data set such as the date it was created and the number of rows (or observations) and columns (or variables).

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_41_0.png)

### Columns tab

If you click the Columns tab, SAS displays information about the columns (or variables) in that data set. The variable name, type, and length are displayed along with any formats or informats assigned to the variable. The variable labels are also displayed in this window, but to see them you need to scroll to the right.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_41_1.png)

If you have lots of variables in your data set, using the sort and find features can make your work easier. You can sort any of these columns alphabetically by clicking the column heading. This window shows the variables sorted by name. You can find a column by typing its name in the box labeled **Find column name**.

## 1.13 Using SAS System Options

System options are parameters you can change that affect SAS—how it works, what the output looks like, how much memory is used, error handling, and a host of other things. SAS makes many assumptions about how you want it to work. This is good. You do not want to specify every little detail each time you use SAS. However, you may not always like the assumptions SAS makes. System options give you a way to change some of these assumptions.

Not all options are available for all operating environments. A list of options specific to your operating environment appears in the SAS Help and Documentation. You can see a list of system options and their current values by opening the SAS System Options window, or by using the OPTIONS procedure. To use the OPTIONS procedure, submit the following SAS program and view the results in the SAS log:

```
PROC OPTIONS;
RUN;
```

There are four ways to specify system options. Some options can be specified using only some of these methods. The SAS Help and Documentation for your operating environment tells you which methods are valid for each system option:

- 1. Create a SAS configuration file which contains settings for the system options. This file is accessed by SAS every time SAS is started. Configuration files are created by systems administrators. (This could be you if you are using a PC.)
- 2. Specify system options at the time you start up SAS from your system’s prompt (called the invocation).
- 3. Change selected options in the SAS System Options window if you are using the SAS windowing environment.
- 4. Use the OPTIONS statement as a part of your SAS program.

The methods are listed here in order of increasing precedence: method 2 will override method 1, method 3 will override method 2, and so forth. If you are using the SAS windowing environment, methods 3 and 4, the SAS System Options window and OPTIONS statement, will override each other—so whichever was used last will be in effect. Only the last two methods are covered here. The first two methods are very system dependent. To find out more about these methods see the SAS Help and Documentation for your operating environment.

### OPTIONS statement

The OPTIONS statement is part of a SAS program and affects all steps that follow it. It starts with the keyword OPTIONS and follows with a list of options and their values. For example

```
OPTIONS LEFTMARGIN = 1IN NODATE;
```

The OPTIONS statement is one of the special SAS statements which do not belong to either a PROC or a DATA step. This global statement can appear anywhere in your SAS program, but it usually makes the most sense to let it be the first line in your program. This way you can easily see which options are in effect. If the OPTIONS statement is in a DATA or PROC step, then it affects that step and the following steps. Any subsequent OPTIONS statements in a program override previous ones.

### SAS System Options window

You can view and change SAS system options through the SAS System Options window. Open it either by typing OPTIONS in the command area on your screen, or by selecting Tools ▶ Options ▶ System from the menu bar. To change the value of an option, first select the option category by clicking the appropriate item on the left side of the screen. A list of options and their current values will appear on the right side of the screen. Right-click the option itself to modify the value or set it to the default.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_43_0.png)

### Options for printed results

The following are some system options you might want to use that affect the appearance of results in formats meant for printing (in other words not HTML).

- CENTER | NOCENTER
- DATE | NODATE
- NUMBER | NONUMBER
- ORIENTATION = orientation
- PAGENO = n
- RIGHTMARGIN = n
- LEFTMARGIN = n
- TOPMARGIN = n
- BOTTOMMARGIN = n

controls whether output is centered or left-justified. Default is CENTER.

controls whether or not today's date will appear at the top of each page of output. Default is DATE.

controls whether or not page numbers appear on each page of SAS output. Default is NUMBER.

specifies the orientation for printing output, either LANDSCAPE or PORTRAIT. Default is PORTRAIT.

starts numbering output pages with n. Default is 1.

specifies the size of the margin (such as 0.75in or 2cm) to be used for printing output. Default is 0.00in.

## 2

> “Practice is the best of all instructors.”

PUBLIUS SYRUS, CIRCA 42 B.C.

> “We all learned by doing, by experimenting (and often failing), and by asking questions.”

JAY JACOB WIND

From Bartlett's Familiar Quotations 13th edition, by John Bartlett, copyright 1955 by Little Brown & Company. Public domain. From the SAS ListServ, March 15, 1994. Reprinted by permission of the author.
