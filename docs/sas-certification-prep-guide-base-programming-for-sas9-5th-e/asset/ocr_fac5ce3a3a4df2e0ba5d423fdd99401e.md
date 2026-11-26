# Output 4.5 PROC PRINT Output: Work.Shoes Data Set

| Obs | VAR1 | VAR2 | VAR3 | VAR4 | VAR5 | VAR6 | VAR7 |
|---|---|---|---|---|---|---|---|
| 1 | Africa | Boot | Addis Ababa | 12 | 29761 | 191821 | 769 |
| 2 | Asia | Boot | Bangkok | 1 | 1996 | 9576 | 80 |
| 3 | Canada | Boot | Calgary | 8 | 17720 | 63280 | 472 |
| 4 | Central America/Caribbean | Boot | Kingston | 33 | 102372 | 393376 | 4454 |
| 5 | Eastern Europe | Boot | Budapest | 22 | 74102 | 317515 | 3341 |
| 6 | Middle East | Boot | Al-Khobar | 10 | 15062 | 44658 | 765 |
| 7 | Pacific | Boot | Auckland | 12 | 20141 | 97919 | 962 |
| 8 | South America | Boot | Bogota | 19 | 15312 | 35805 | 1229 |
| 9 | United States | Boot | Chicago | 16 | 82483 | 305061 | 3735 |
| 10 | Western Europe | Boot | Copenhagen | 2 | 1663 | 4657 | 129 |

# Example: Importing a Tab-Delimited File

This example imports a tab-delimited file and creates a temporary SAS data set Work.Class.

```
proc import datafile='C:\\Users\\Student1\\cert\\class.txt' /* ... */;
   dbms=tab
   out=class
   replace;
   delimiter='09'x; /* ... */;
run;
proc print data=class;
run;
```

+   1 Specify the input file. DATAFILE= specifies the input data file, and OUT= specifies the output data set. DBMS= specifies the type of data to import. If the file type is TXT, then the DBMS= option is TAB. The REPLACE option overwrites an existing SAS data set. GETNAMES= statement defaults to YES.

+   2 Specify the delimiter. On an ASCII platform, the hexadecimal representation of a tab is '09'x. On an EBCDIC platform, the hexadecimal representation of a tab is '05'x.