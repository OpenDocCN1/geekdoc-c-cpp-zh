```
RUN;
OPTIONS ORIENTATION=LANDSCAPE;
ODS SELECT variables;
PROC CONTENTS DATA=sashelp.class;
RUN;
OPTIONS ORIENTATION=PORTRAIT;
PROC MEANS DATA=sashelp.class;
VAR AGE HEIGHT WEIGHT;
RUN;
ODS PDF CLOSE;
```

Figure 6.2 shows the output from the code above. It's scrolled down so you can see parts of all three pages in the window.

# Figure 6.2: Changing page orientation within a file