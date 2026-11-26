# Chapter Quiz

Select the best answer for each question. Check your answers using the answer key in the appendix.

+   1. Which of the following statements is false when you use the BY statement with the SET statement?
+   a. The data sets listed in the SET statement must be indexed or sorted by the values of the BY variable or variables.
+   b. The DATA step automatically creates two variables, FIRST. and LAST., for each variable in the BY statement.
+   c. FIRST. and LAST. identify the first and last observation in each BY group, respectively.
+   d. FIRST. and LAST. are stored in the data set.

+   2. Your data does not require any preprocessing if the observations in all of the data sets occur in which of the following patterns?
+   a. Ascending or descending character order.
+   b. Ascending or descending numeric order.
+   c. The data must be grouped in some way.
+   d. All of the above.

+   3. Which temporary variables are available for DATA step programming during BY-group processing only, but are not added to the data set?
+   a. FIRST.variable and LAST.variable.
+   b. _N_ and _ERROR_ variables.
+   c. Both a and b.
+   d. None of the above.

4. Which program below creates the following output?

| Obs | Account | Name | Type | Transaction |
|---|---|---|---|---|
| 1 | 7821 | MICHELLE STANTON | A | 304.45 |
| 2 | 1086 | KATHERINE MORRY | A | 64.98 |
| 3 | 6201 | MARY WATERS | C | 45.00 |
| 4 | 6621 | WALTER LUND | C | 234.76 |
| 5 | 7821 | ELIZABETH WESTIN | C | 188.23 |
| 6 | 0265 | JEFFREY DONALDSON | C | 78.90 |
| 7 | 1118 | ART CONTUCK | D | 57.69 |
| 8 | 2287 | MICHAEL WINSTONE | D | 145.89 |
| 9 | 0556 | LEE MCDONALD | D | 70.82 |
| 10 | 1010 | MARTIN LYNN | D | 150.55 |