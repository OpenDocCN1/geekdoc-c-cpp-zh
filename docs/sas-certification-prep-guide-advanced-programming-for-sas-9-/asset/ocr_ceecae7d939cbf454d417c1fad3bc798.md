string that is a physical filename. Like automatic variables, the FILEVAR= variable is not written to the data set.

3. Given the following program, which table correctly shows the corresponding values of the variables x and readfile?

```
data work.revenue;
   do x = 8, 9, 10;
   readfile=compress("c:\data\month"
   !put(x,2.)!!".dat", ' ');
   do until (lastsobe);
   infile temp filevar=nextfile
   end=lastsobe;
   input Date : date7. Location $
   Sales : dollar10.2;
   output;
   end;
   stop;
run;
```

| When x= | readfile= |
|---|---|
| 8 | month8 dat |
| 9 | month9 dat |
| 10 | month10 dat |

| When x= | readfile= |
|---|---|
| 8 | c:\data\month8 dat |
| 9 | c:\data\month9 dat |
| 10 | c:\data\month10 dat |

| When x= | readfile= |
|---|---|
| 8 | c:\data\month 8.dat |
| 9 | c:\data\month 9.dat |
| 10 | c:\data\month10.dat |

| When x= | readfile= |
|---|---|
| 8 | month8 |
| 9 | month9 |
| 10 | month10 |

Correct answer: b