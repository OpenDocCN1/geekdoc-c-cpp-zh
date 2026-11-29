The following program contains two PROC REPORTs. In the first, Region and Type are both defined as group variables. In the second, Region is still a group variable, but Type is an across variable. Notice that the two COLUMN statements are the same except for punctuation added to the second procedure to cross the across variable with the analysis variables.

```
```sas
DATA natparks;
   INFILE 'c:\\MyRawData\\Parks.dat';
   INPUT Name $ 1-21 Type $ Region $ Museums Camping;
RUN;

* Region and Type as GROUP variables;
PROC REPORT DATA = natparks NOWINDOWS;
   COLUMN Region Type Museums Camping;
   DEFINE Region / GROUP;
   DEFINE Type / GROUP;
   TITLE 'Summary Report with Two Group Variables';
RUN;

* Region as GROUP and Type as ACROSS with sums;
PROC REPORT DATA = natparks NOWINDOWS;
   COLUMN Region Type,(Museums Camping);
   DEFINE Region / GROUP;
   DEFINE Type / ACROSS;
   TITLE 'Summary Report with a Group and an Across Variable';
RUN;
```
```

Here is the resulting output:

# Summary Report with Two Group Variables

| Region | Type | Museums | Camping |
|---|---|---|---|
| East | NM | 2 | 0 |
|  | NP | 8 | 12 |
| West | NM | 3 | 7 |
|  | NP | 18 | 29 |

# Summary Report with a Group and an Across Variable

<table>
  <thead>
    <tr><th rowspan="3">Region</th><th colspan="4">Type</th></tr>
    <tr><th colspan="2">NM</th><th colspan="2">NP</th></tr>
    <tr><th>Museums</th><th>Camping</th><th>Museums</th><th>Camping</th></tr>
  </thead>
  <tbody>
    <tr><td>East</td><td>2</td><td>0</td><td>8</td><td>12</td></tr>
    <tr><td>West</td><td>3</td><td>7</td><td>18</td><td>29</td></tr>
  </tbody>
</table>

10 If you have any display or order variables in the COLUMN statement, SAS will produce a detail report instead of consolidating data into summary groups.

11 To request other statistics, see section 4.22.