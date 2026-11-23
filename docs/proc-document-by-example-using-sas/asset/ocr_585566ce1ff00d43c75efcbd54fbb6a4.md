# Main Title (OBTITLE1 or OBTITLE)
Second Main Title (OBTITLE2)

Subtitle (OBTITLE) (A non-null value blanks out PROCTITLE name - e.g. ' The UNIVARIATE Procedure')
A second subtitle (OBSTITLE2)

Next comes the BYLINE
Sex=F

First Before Note (OBBNOTE1)
Second Before Note (OBBNOTE2)

| | Moments | |
|---|---|---|
| N | 9 | Sum Weights | 9 |
| Mean | 60.5888889 | Sum Observations | 545.3 |
| Std Deviation | 5.0183275 | Variance | 25.1836111 |

First After Note (OBANOTE)
Second After Note (OBANOTE2)

First Footnote (OBFOOTN)
Second Footnote (OBFOOTN2)

To start the extended example, return to the document mylib.chap7 that you created in Program 7.1.
Consider the replay of the example#1 folder to the PDF destination.

# Program 7.4: REPLAY Statement for the Extended Example Folder

```
ods pdf file="program7_4.pdf";
proc document name=mylib.chap7;
replay example#1;
run;
quit;
ods pdf close;
```

Output 7.4 shows the replayed output. The page breaks need adjustment; ideally, there should be one graph and one table on each page. As the chapter progresses, this output includes more details that make it readable as a report.

# Output 7.4: The Starting Replay