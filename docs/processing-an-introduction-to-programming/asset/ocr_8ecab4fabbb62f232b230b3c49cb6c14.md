$$y = x + 10$$

uses the variable `x` as a kind of placeholder for a number that will be filled in later. It is as if there is an empty box named "x" into which a number will be inserted later:

$$y = \boxed{x} + 10$$

For example, if we supply 9 as the value of x,

$$y = \boxed{9} + 10$$

then our expression produces 19 as the resulting value that is assigned to `y`.

A variable used in computer programming is also analogous to a cell in a spreadsheet. A computer’s memory is actually somewhat like a spreadsheet, in that it is comprised of many individual storage locations, each of which has a unique address. For example, in the following spreadsheet, the cell with the address A1 currently contains the value 25:

| | A | B |
|---|---|---|
| 1 | 25 | |
| 2 | | |

In this spreadsheet, we could create a formula that makes use of the value stored in this cell. For example, the formula

```
= A1 * 10
```

would produce 250 as its result.

However, remembering cell addresses can be tedious. Fortunately, most spreadsheet programs also allow us to give a *name* to a cell. For example, in the case of the following spreadsheet, the cell at location A1 has been given the name "total":

| | A | B |
|---|---|---|
| 1 | 25 | |
| 2 | | |

Thus, when formulas are created in this spreadsheet, the cell in address location A1 can now be referenced using the name "total" instead. For example, the formula

```
= total * 10
```

would still produce 250 as its result.

Similarly, in computer programming, a variable is a *storage location*. Behind the scenes, each variable has a unique address (a unique binary number) that describes its location within the computer’s memory. Fortunately, each variable is also given a *name*. Thus, it is not necessary for us to know the actual address of this memory location. Rather, as we’ll