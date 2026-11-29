The following program is the same as the one in the previous section except that the FORMAT=, BOX=, and MISSTEXT= options have been added. Notice that the FORMAT= option goes in the PROC statement, while the BOX= and MISSTEXT= options go in the TABLE statement following a slash. Because the BOX= option serves as a title, a null TITLE statement is used to remove the usual slash.

```
DATA boats;
   INFILE 'C:\MyRawData\Boats.dat';
   INPUT Name $ 1-12 Port $ 14-20 Locomation $ 22-26 Type $ 28-30
      Price 32-37 Length 39-41;
RUN;
* PROC TABULATE report with options;
PROC TABULATE DATA = boats.FORMAT=DOLLAR9.2;
   CLASS Locomation Type;
   VAR Price;
   TABLE Locomation All, MEAN*Price* (Type ALL)
      /BOX="Full Day Excursions" MISSTEXT='none';
   TITLE;
RUN;
```

Here is the enhanced output:

| | Mean |
| | Price |
| | Type | cat | sch | yac | All |
| Full Day Excursions | Locomotion | power | $73.50 | none | $79.97 | $76.09 |
| | | sail | $102.48 | $136.25 | $72.95 | $110.08 |
| | All | | $85.09 | $136.25 | $77.63 | $93.08 |

Notice that all the data cells now use the DOLLAR9.2 format as specified in the FORMAT= option. The text “Full Day Excursions” now appears in the upper left corner which was empty in the previous section. In addition, the one data cell with no data now shows the word “none” instead of a period.