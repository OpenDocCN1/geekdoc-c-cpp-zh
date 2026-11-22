Figure 2.6 shows the output. As you see, we receive only one output object this time.

# Figure 2.6: Demonstration of ODS SELECT statement

![](bbox=[0.06, 0.095, 0.96, 0.41])

Now let's try excluding just the Variables object.

```
ODS EXCLUDE Variables;
ODS HTML;
PROC CONTENTS DATA=sashelp.class;
RUN;
ODS HTML CLOSE;
```

Figure 2.7 shows the output from the code above.

# Figure 2.7: Demonstration of the ODS EXCLUDE statement