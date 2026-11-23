
## Combining Data Sets using the OUTPUT Destination

| Obs | Origin | Type | VarName | Quantile | Estimate |
|---|---|---|---|---|---|
| 1 | Asia | SUV | MPG_Highway | 100% Max | 27.0 |
| 2 | Asia | SUV | MPG_Highway | 99% | 27.0 |
| 3 | Asia | SUV | MPG_Highway | 95% | 27.0 |
| 4 | Asia | SUV | MPG_Highway | 90% | 26.0 |
| 5 | Asia | SUV | MPG_Highway | 75% Q3 | 24.0 |
| 6 | Asia | SUV | MPG_Highway | 50% Median | 21.0 |
| 7 | Asia | SUV | MPG_Highway | 25% Q1 | 19.0 |
| 8 | Asia | SUV | MPG_Highway | 10% | 17.0 |
| 9 | Asia | SUV | MPG_Highway | 5% | 17.0 |
| 10 | Asia | SUV | MPG_Highway | 1% | 17.0 |
| 11 | Asia | SUV | MPG_Highway | 0% Min | 17.0 |
| 12 | Asia | SUV | MPG_City | 100% Max | 22.0 |
| 13 | Asia | SUV | MPG_City | 99% | 22.0 |
| 14 | Asia | SUV | MPG_City | 95% | 22.0 |
| 15 | Asia | SUV | MPG_City | 90% | 21.0 |

While outside the scope of this chapter, the ODS OUTPUT destination has additional options to explore, such as controlling whether output is saved to a single large data set or to many smaller ones.

## The ODS OUTPUT Destination with the Document

When you use the REPLAY statement to send procedure output that is stored in the document to the OUTPUT destination, the ODS OUTPUT destination can create the same data sets that are created when the procedure output is sent directly to the OUTPUT destination.

Program 8.3 shows how the process works when the document is involved. As with the discussion in Chapter 2, “The ODS DOCUMENT Destination,” there is an intermediate step involved in saving the SAS procedure output to the document.

### Program 8.3: ODS OUTPUT and ODS DOCUMENT Together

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

### Output 8.3a: Replay of Basic.Measures WORK.B Output to Data Set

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

### Output 8.3b: Quantiles WORK.Q Output to Data Set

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

Figure 8.2 shows the process behind this program. As with Program 8.1, the ODS OUTPUT statement 1 in Program 8.3 declares which ODS output will be turned into data sets, based on the ODS name as well as on the name of the SAS data set that will hold that output.

The REPLAY statement now uses the / DEST=OUTPUT 2 option to direct output to the data OUTPUT destination. The name of the file that is created is in the ODS output statement. The output data set is *not* named output. The OUTPUT destination is waiting offstage for the specific output objects for which it is listening. Strictly speaking, it is not necessary to include this option because the DOCUMENT procedure will send output to all open destinations. In this instance, only the OUTPUT destination is of interest. Thus, when you use the DEST=OUTPUT option, only the OUTPUT destination receives the output.

It is always good practice to close any destination when you are finished writing to it. The OUTPUT destination is no exception. 3

Figure 8.2 differs from Figure 8.1 in that the UNIVARIATE procedure output has been replaced with a REPLAY statement from the DOCUMENT procedure.

### Figure 8.2: ODS with the DOCUMENT

| Listing of: | MyLib.Quickstart\\outreplay#1 |
| Order by: | Insertion |
| Number of levels: | All |
| Path | Type |
| outreplay#1\\Univariate#1 | Dir |
| outreplay#1\\Univariate#1\\MPG_Highway#1 | Dir |
| outreplay#1\\Univariate#1\\MPG_Highway#1\\Moments#1 | Table |
| outreplay#1\\Univariate#1\\MPG_Highway#1\\BasicMeasures#1 | Table |
| outreplay#1\\Univariate#1\\MPG_Highway#1\\TestsForLocation#1 | Table |
| outreplay#1\\Univariate#1\\MPG_Highway#1\\Quantiles#1 | Table |
| outreplay#1\\Univariate#1\\MPG_Highway#1\\ExtremeObs#1 | Table |

REPLAY/DEST=OUTPUT

Output Destination Waits for BasicMeasures and Quantiles output objects to be produced.

| Quantile | Estimate |
|---|---|
| 100% Max | 27.0000 |
| 99% | 27.0000 |
| 95% | 27.0000 |
| 90% | 26.0000 |
| 75% Q3 | 24.0000 |
| 50% Median | 21.0000 |
| 25% Q1 | 19.0000 |
| 10% | 17.0000 |
| 5% | 17.0000 |
| 1% | 17.0000 |
| 0% Min | 17.0000 |

| Location | | Variability | |
|---|---|---|---|
| Mean | 21.68000 | Std Deviation | 3.00998 |
| Median | 21.00000 | Variance | 9.06000 |
| Mode | 19.00000 | Range | 10.00000 |
| | | Interquartile Range | 5.00000 |

## Combining Data Sets from the Document

Now that you have seen how to create data sets from procedure output that is stored in the document, you should also realize that you can do anything with those data sets that you can do with DATA step code.

Here is a situation that would be difficult to accomplish without the ODS document. Assume that the original data set for this analysis, WORK.CARS, was missing. Furthermore, what if you had no practical way to restore the original data set or run the original analysis code? Now, what if you are asked to compare figures that would ordinarily be kept in separate tables? For example, how does the median of Miles per Gallon compare for cars in different countries and types? With the ODS document, this is easy. You can replay document objects to the OUTPUT destination data set and extract the records that pertain to the median. Program 8.4 shows how this is done:

```
Program 8.4: Combining Reports Using the OUTPUT Destination
ods output basics=b quantiles=q moments=m;
title "Combining Data Sets using the OUTPUT Destination";
proc document name=myLib.quickstart;
replay univariate (where=(_path_ ^? 'MPG')) / dest=output ;
run;
quit;
ods output close;
```

Output 8.4 shows excerpts from each table. Once the OUTPUT destination creates your data in tabular form, you can combine them into new exhibits. The remaining programs in this section illustrate one application, and you can imagine many others. Although the moments object is not used again, it is kept because it frequently has handy reference information, such as the number of cars in each class.

### Output 8.4: Output Tables Used to Build Combined Exhibit

### Moments

| Obs | Origin | Type | VarName | Label1 | cValue1 | nValue1 | Label2 | cValue2 | nValue2 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Asia | SUV | MPG_City | N | 25 | 25.000000 | Sum Weights | 25 | 25.000000 |
| 2 | Asia | SUV | MPG_City | Mean | 17.32 | 17.320000 | Sum Observations | 433 | 433.000000 |
| 3 | Asia | SUV | MPG_City | Std Deviation | 2.76465791 | 2.764658 | Variance | 7.64333333 | 7.643333 |
| 4 | Asia | SUV | MPG_City | Skewness | 0.12662092 | 0.126621 | Kurtosis | -0.8227381 | -0.822738 |
| 5 | Asia | SUV | MPG_City | Uncorrected SS | 7683 | 7683.000000 | Corrected SS | 183.44 | 183.440000 |
| 6 | Asia | SUV | MPG_City | Coeff Variation | 15.9622281 | 15.962228 | Std Error Mean | 0.55293158 | 0.552932 |

### Basic Measures

| Obs | Origin | Type | VarName | LocMeasure | LocValue | VarMeasure | VarValue |
|---|---|---|---|---|---|---|---|
| 1 | Asia | SUV | MPG_City | Mean | 17.32000 | Std Deviation | 2.76466 |
| 2 | Asia | SUV | MPG_City | Median | 17.00000 | Variance | 7.64333 |
| 3 | Asia | SUV | MPG_City | Mode | 17.00000 | Range | 9.00000 |
| 4 | Asia | SUV | MPG_City | | | Interquartile Range | 4.00000 |
| 5 | Asia | SUV | MPG_Highway | Mean | 21.68000 | Std Deviation | 3.00998 |
