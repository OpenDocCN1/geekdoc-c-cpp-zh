# The ODS OUTPUT Destination with the Document

When you use the REPLAY statement to send procedure output that is stored in the document to the OUTPUT destination, the ODS OUTPUT destination can create the same data sets that are created when the procedure output is sent directly to the OUTPUT destination.

Program 8.3 shows how the process works when the document is involved. As with the discussion in Chapter 2, “The ODS DOCUMENT Destination,” there is an intermediate step involved in saving the SAS procedure output to the document.

Program 8.3: ODS OUTPUT and ODS DOCUMENT Together

```
ods output quantiles=q
    basic.measures=b;
proc document name=my.lib.quickstart;
    replay / dest=output;
    run;
    quit;
ods output close;
```

Program 8.3 produces no printable output. It does, however, create the two data sets that are excerpted as Output 8.3.

Output 8.3a: Replay of Basic.Measures WORK.B Output to Data Set

| Type | VarName | Measure of Location | Value of Measure of Location | Measure of Variability | Value of Measure of Variability |
|---|---|---|---|---|---|
| SUV | MSRP | Mean | 29569.0 | Std Deviation | 11843 |
| SUV | MSRP | Median | 27560.0 | Variance | ******** |
| SUV | MSRP | Mode | . | Range | 47637 |
| SUV | MSRP | | - | Interquartile Range | 13391 |
| SUV | Invoice | Mean | 26916.5 | Std Deviation | 9965 |
| SUV | Invoice | Median | 24843.0 | Variance | 99294671 |
| SUV | Invoice | Mode | . | Range | 39506 |
| SUV | Invoice | | - | Interquartile Range | 11554 |

Output 8.3b: Quantiles WORK.Q Output to Data Set

| Origin | Type | VarName | Quantile | Estimate |
|---|---|---|---|---|
| Asia | SUV | MSRP | 100% Max | 64800 |
| Asia | SUV | MSRP | 99% | 64800 |
| Asia | SUV | MSRP | 95% | 54765 |
| Asia | SUV | MSRP | 90% | 45700 |
| Asia | SUV | MSRP | 75% Q3 | 33840 |
| Asia | SUV | MSRP | 50% Median | 27560 |
| Asia | SUV | MSRP | 25% Q1 | 20449 |
| Asia | SUV | MSRP | 10% | 18892 |
| Asia | SUV | MSRP | 5% | 18690 |
| Asia | SUV | MSRP | 1% | 17163 |
| Asia | SUV | MSRP | 0% Min | 17163 |
| Asia | SUV | Invoice | 100% Max | 56455 |
| Asia | SUV | Invoice | 99% | 56455 |

Figure 8.2 shows the process behind this program. As with Program 8.1, the ODS OUTPUT statement 1 in Program 8.3 declares which ODS output will be turned into data sets, based on the