# Figure 10.15 Selecting Matching Observations

| Obs | ID | Age | Sex | BirthDate | Visit | SysBP | DiasBP | Weight | VisitDate |
|---|---|---|---|---|---|---|---|---|---|
| 1 | A001 | 23 | M | 05/22/86 | 1 | 140 | 85 | 195 | 11/05/09 |
| 2 | A001 | 38 | M | 05/22/86 | 2 | 138 | 90 | 198 | 10/13/09 |
| 3 | A001 | 35 | M | 05/22/86 | 3 | 145 | 95 | 200 | 07/04/09 |
| 4 | A002 | 22 | M | 06/15/74 | 1 | 121 | 75 | 168 | 04/14/09 |
| 5 | A003 | 38 | F | 08/17/83 | 1 | 118 | 68 | 125 | 08/12/09 |
| 6 | A003 | 41 | F | 08/17/83 | 2 | 112 | 65 | 123 | 08/21/09 |
| 7 | A004 | 26 | F | 01/27/70 | 1 | 143 | 86 | 204 | 03/30/09 |
| 8 | A005 | 33 | F | 02/24/61 | 1 | 136 | 76 | 174 | 02/27/09 |
| 9 | A005 | 31 | F | 02/24/61 | 2 | 132 | 78 | 175 | 07/11/09 |
| 10 | A005 | 29 | F | 02/24/61 | 3 | 134 | 78 | 176 | 04/16/09 |

SAS evaluates the expression within an IF statement to produce a result that is either nonzero, zero, or missing. A nonzero and nonmissing result causes the expression to be true; a zero or missing result causes the expression to be false.

It is possible to specify the subsetting IF statement from the previous example in either of the following ways. The first IF statement checks specifically for a value of 1. The second IF statement checks for a value that is neither missing nor 0 (which for IN= variables is always 1).

```
if indcog=1 and invisit=1;
if indcog and invisit;
```

# Chapter Quiz

Select the best answer for each question. Check your answers using the answer key in the appendix.

1. Which program combines Work.One and Work.Two to produce Work.Three?

![](bbox=[0.3, 0.71, 0.82, 0.82])

```
a. data work.three,
set work.one;
set work.two;
run;
proc print data=work.three;
run;
```