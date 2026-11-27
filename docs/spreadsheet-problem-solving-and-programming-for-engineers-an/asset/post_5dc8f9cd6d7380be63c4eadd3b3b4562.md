
## 3.2 NAMING CELLS

In engineering and scientific calculations, numerical quantities are stored in cells. The cells, of course, have their respective addresses, but they also represent variables in equations. This presents a problem to the user – relating the cell addresses that appear in cell formulas with the actual quantities that have meaning in the problem being solved. One common technique is to place _cell tag labels_ in adjacent cells. For example, if we are going to implement the calculation of Equation 3.1 on a spreadsheet, the initial setup might look like Figure 3.10. The cells to the right of the tag labels would contain the values and formulas. The cells to the right of the figure in column C could contain labels of the units of the adjacent quantities in column B.

Excel provides a feature to carry cell identification one important step further. For the example in Figure 3.10, we can create _names_ for the cells in the column B and choose the labels in column A as the names. One common way to do this is to select the cell in question, for example B1, and type the name into the Name Box, a, and press the Enter key. This is shown in Figure 3.11. To be sure, cell B1 can still be referenced by its cell address, but now it has an alternate identification, a relevant name. The name is an absolute reference and will not shift if a formula referencing it is copied.

An alternate method to create a name is to transfer a label from an adjacent cell. After selecting the adjacent cells that hold the name and the value, use the Ribbon commands, Formulas → Defined Names → Create from Selection.

| | A | B |
|---|---|---|
| 1 | a | |
| 2 | b | |
| 3 | eps | |
| 4 | S | |

FIGURE 3.10 Initial setup for calculation of surface area of oblate spheroid.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_91_0.png)

FIGURE 3.11 Using the Name Box (the circle) to create a cell name.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_92_0.png)

FIGURE 3.12 Creating a name from a label in an adjacent cell.

The final step is shown in Figure 3.12. Once this operation is complete, you always want to select the named cell and confirm the name appears in the Name Box. Similarly, it is possible to transfer more than one label to adjacent cells. This is shown in Figure 3.13.

Once a name is created for a cell, pointing to that cell in creating a formula in another cell will automatically enter the name and not the cell address. This is shown in brief in Figure 3.14.

The great advantage of using named cells is that formulas in other cells will immediately look familiar without having to go through the step of relating a cell address to each equation variable. Also, named cells provide for greater reliability. As you will find out in later chapters, named cells are very important in VBA programming.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_92_1.png)

FIGURE 3.13 Creating names from labels in adjacent cells.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_92_2.png)

FIGURE 3.14 Pointing to a named cell.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_93_0.png)

FIGURE 3.15 Name Manager icon.

There are restrictions that come into play when creating names. First, and logically, you cannot have a name that is also a cell address. For example, you cannot name a cell x1. If xi is a meaningful variable to you, you can use x_1 or x1_ instead. If you attempt to enter a cell address in the Name Box, it will jump to that cell. If you attempt to transfer an x1 label to an adjacent cell as a name, Excel will modify the name to x1_1. You cannot use R or C as a name nor R or C followed by any numeral and any other characters. This is because of the conflict with the legacy R1C1 method of cell addressing (see Note 1). The name must be a contiguous character string with no spaces. If you are ever concerned about whether a name is valid, you can try to transfer it from a label and observe the result.

The remaining topic regarding names is how to change them or the addresses to which they refer. You cannot use the Name Box to change or delete a name. The Defined Names group on the Formula tab of the Ribbon is used for this. The general tool is the Name Manager with the command icon shown in Figure 3.15. Opening the Name Manager, we see the display in Figure 3.16. We see here options for creating a new name, similar to using the Name Box or Create from Selection, editing an existing name (changing its spelling or modifying its Refers to: cell address), or deleting the name.

By default, names are defined for use throughout the workbook, i.e., on all worksheets. This is described on the term scope and is shown in Figure 3.15 as Workbook for all names there. On occasion, we may wish to restrict the scope of

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_94_0.png)

FIGURE 3.17 Creating a name with worksheet scope.

a name just to the worksheet where it is defined. That is common when the same name is to be used on multiple worksheets. To do this, you use the New... button on the Name Manager or the Define Name command in the Defined Names group on the Ribbon. Creating a name with Worksheet scope is illustrated in Figure 3.17. You will see here that the Scope has been selected from the drop-down list as Sheet1.

### Example 3.2 Implementing Formulas for the Oblate Spheroid Using Names

Given the spreadsheet depicted in Figure 3.17, we can enter example values for the major and minor semiaxes, a = 10, b = 8, and then enter a formula to compute the eccentricity, e. The resulting spreadsheet is shown in Figure 3.18. With the values for a, b and c in hand, we can now enter the formulas for surface area, S, and volume, V, based on Equations 3.1 and 3.2. These steps are captured in Figure 3.19. Notice how well the entered formulas relate to the original algebraic versions.

A scenario that sometimes presents itself is when a formula has been created using cell addresses, and later on, one or more cell names are created. When the names are created, the cell addresses in the formulas do not update to the names. The key to updating to names is the Apply Names command on

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_95_0.png)

FIGURE 3.19 Completion of formulas for the surface area and volume of an oblate spheroid.

the Defined Name drop-down list in the Defined Names group. An example is illustrated in Figure 3.20. It is possible to apply more than one name at a time by selecting more names from the Apply Names list.^1 After creating several names, you will notice that, if you select the drop-down arrow on the right side of the Name Box, a list of current names is displayed. You can click a name, and its cell will be located. This is an excellent way to familiarize yourself with a spreadsheet that is new to you, created by others, or even a spreadsheet you created some time ago. Additionally, with larger spreadsheets, there may be tens, possibly hundreds, of names. Even when there are a few names, good documentation suggests that there be a nomenclature table. This can be created in its own worksheet using the Paste List command found in the Paste Name window available from Use in Formula drop-down list in the Defined Names group of the Ribbon. Figure 3.21 illustrates the steps.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_95_1.png)

FIGURE 3.20 Applying a name to a formula to convert a cell address.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_96_0.png)

FIGURE 3.21 Creating a nomenclature table using Paste List from the Paste Name window.

| Name | Description | Location |
|---|---|---|
| a | major semiaxis | =Sheet1!$B$1 |
| b | minor semiaxis | =Sheet1!$B$2 |
| eps | eccentricity | =Sheet1!$B$3 |
| S | surface area | =Sheet1!$B$4 |

FIGURE 3.22 Formatted nomenclature table on its own worksheet with modified tab.

With a little work, the list can be converted into a meaningful nomenclature table, and the sheet tab can be modified to Nomenclature. This is shown in Figure 3.22. An informative nomenclature table will be very helpful to others who inherit the spreadsheet.

Experience has shown that spreadsheet applications grow in scope over time. If good organization and, in particular, the use of names are not adopted, the application may become so unwieldy that the spreadsheets are unfamiliar for a new user/developer (or even you, if you haven’t worked with the spreadsheet in a while). In such cases, a common alternative is to start over from scratch. Just the well-documented use of names can avoid this inefficient, uneconomical “reinvention of the wheel.” You will find that we use names extensively in this text.

That does leave one lingering question. When not to use names? The common situation when cell addresses are used is when formulas are copied down adjacent to a table. Relative addressing provides an advantage using the autofill feature of Excel. Even then, the use of an array formula may be a better alternative. Array formulas are introduced later in this chapter.

## 3.3 CREATING FORMULAS USING EXCEL'S OPERATORS

In implementing scientific and engineering calculations on the spreadsheet, we translate algebraic formulas into Excel expressions. The algebraic formulas are
