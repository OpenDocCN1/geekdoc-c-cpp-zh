
![](img/f1b4a785ba4bd1b5fcca58e87f49466a_783_0.png)

Figure 15-45 Typical execution of BookQuery program

- 7. Create an application that displays statistics about a database table when a user clicks various buttons. Using the HonestRalphsUsedCars database in your downloadable student files, display a count of the records, the most expensive car, and the least expensive car. Figure 15-46 shows the program before the user has clicked any buttons and after the user has clicked one of the buttons. Save the project as CarStatistics.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_783_1.png)

Figure 15-46 Typical execution of CarStatistics program before and after the user has clicked a button

- 8. Create an application that allows a user to display cars of different makes. Use the HonestRalphsUsedCars database in your downloadable student files. Your application should contain four check boxes labeled “Ford,” “Chevrolet,” “Cadillac,” and “All”. The user should be able to click any combination of check boxes to see the color, year, make, and price for each car with the desired make. For example, when the user clicks “Cadillac” and “Chevrolet”, only those cars are displayed. Save the project as CarFinderByMake.

- 9. Create an application in which all of the cars in a database are displayed in a checked list box. When the user makes a selection, the car’s price is displayed, as shown in Figure 15-47. Use the HonestRalphsUsedCars database in your downloadable student files. Save the project as CarPriceFinder.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_784_0.png)

Figure 15-47 Execution of CarPriceFinder project

- 10. Create an application in which the user can select movies to view by entering part of the title or part of the director’s name. The user clicks a radio button to choose which type of criterion is used. Then the user can enter all or part of the title’s name or director name into a TextBox. Allow the user to find matches regardless of case. See Figure 15-48 for a typical execution. Use the Movies database in your downloadable student files. Save the project as MovieFinder.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_784_1.png)

Figure 15-48 Typical execution of MovieFinder project

- 11. Create an application in which the user can enter a year to split a list of movies into those released before the indicated year and those released in the indicated year or after. Labels above each list should reflect the user's chosen cut-off year. Each list should be in order by release year. See Figure 15-49 for a typical execution. Use the Movies database in your downloadable student files. Save the project as MovieFinder2.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_785_0.png)

Figure 15-49 Typical execution of MovieFinder2 project

## Debugging Exercises

Each of the following files in the Chapter.15 folder of your downloadable student files has syntax and/or logical errors. In each case, determine the problem and fix the program. After you correct the errors, save each file using the same filename preceded with Fixed. For example, save DebugFifteen1.cs as FixedDebugFifteen1.cs.

- a. DebugFifteen1.cs
- b. DebugFifteen2.cs
- c. DebugFifteen3.cs
- d. DebugFifteen4.cs

## Up For Discussion

- 1. In this chapter, a phone book was mentioned as an example of a database you use frequently. Name some other examples.

- 2. Suppose you have authority to browse your company's database. The company keeps information on each employee's past jobs, health insurance claims, and any criminal records. Also suppose that you want to ask one of your co-workers out on a date. Should you use the database to obtain information about the person? If so, are there any limits on the data you should use? If not, should you be allowed to pay a private detective to discover similar data?

- 3. The FBI's National Crime Information Center (NCIC) is a computerized database of criminal justice information, including data on criminal histories, fugitives, stolen property, and missing persons. The NCIC is available to law enforcement and other criminal justice agencies 24 hours a day. Inevitably, such large systems contain some inaccuracies, and various studies have indicated that perhaps less than half the records in this database are complete, accurate, and unambiguous. Do you approve of the NCIC or object to it? Would you change your mind if the system had no inaccuracies? Is there a level of inaccuracy you would find acceptable to realize the benefits such a system provides?

- 4. What type of data might be useful to a community in the wake of a natural disaster? Who should pay for the expense of gathering, storing, and maintaining this data?

## Operator Precedence And Associativity

When an expression contains multiple operators, their **precedence** controls the order in which the individual operators are evaluated. For example, multiplication has a higher precedence than addition, so the expression 2 + 3 * 4 evaluates as 14 because the value of 3 * 4 is calculated before adding 2. Table A-1 summarizes all operators in order of precedence from highest to lowest.

When you use two operators with the same precedence, the **associativity** of the operators controls the order in which the operations are performed:

- Except for the assignment and conditional operators, all binary operators (those that take two arguments) are **left-associative**, meaning that operations are performed from left to right. For example, 5 + 6 + 7 is evaluated first as 5 + 6, or 11; then 7 is added, bringing the value to 18.

- The assignment operators and the conditional operator (?:) are **right-associative**, meaning that operations are performed from right to left. For example, x = y = z is evaluated as y = z first, and then x is set to the result.

- All unary operators (those that take one argument) are right-associative. If b is 5, the value of -++b is determined by evaluating ++b first (6), then taking its negative value (-6).

You can control precedence and associativity by using parentheses. For example, a + b * c first multiplies b by c and then adds the result to a. The expression (a + b) * c, however, forces the sum of a and b to be calculated first; then the result is multiplied by c.

| Category | Operators | Associativity |
|---|---|---|
| Primary | x.y f(x) a[x] x++ x-- new typeof checked unchecked | left |
| Unary | + - ! ~ ++x --x -x (T)x | right |
| Multiplicative | * / % | left |
| Additive | + - | left |
| Shift | << >> | right |
| Relational | < > <= >= is as | left |
| Equality | == != | left |
| Logical AND | & | left |
| Logical XOR | ^ | left |
| Logical OR | `||` | left |
| Conditional AND | `&&` | left |
| Conditional OR | `||` | left |
| Conditional | ?: | right |
| Assignment | = *= /= %= += -= <<= >>= &= ^= |= | right |

Table A-1 Operator precedence

## Key Terms

The **precedence** of operators controls the order in which individual operators are evaluated in an expression.

The **associativity** of operators controls the order in which operations of equal precedence are performed in an expression.

With **left-associative** operators, operations are performed from left to right.

With **right-associative** operators, operations are performed from right to left.

## Understanding Numbering Systems and Computer Codes

The numbering system with which you are most familiar is the **decimal numbering system**, which is based on ten digits: 0 through 9. When you use the decimal system to express positive whole numbers, no other symbols are available; if you want to express a value larger than 9, you must resort to using multiple digits from the same pool of ten, placing them in columns.

When you use the decimal system, you analyze a multicolumn number by mentally assigning place values to each column. The value of the rightmost column is 1, the value of the next column to the left is 10, the next column is 100, and so on, multiplying the column value by 10 as you move to the left. There is no limit to the number of columns you can use; you simply keep adding columns to the left as you need to express higher values. For example, Figure B-1 shows how the value 305 is represented in the decimal system. You simply sum the value of the digit in each column after it has been multiplied by the value of its column.
