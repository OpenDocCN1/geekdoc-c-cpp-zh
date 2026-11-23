
## Managing Output

Although the primary function of the DOCUMENT procedure is replaying output without re-running the original analysis, another important function that it provides is the ability to manage your output. This section of the quickstart guide begins with learning a document’s contents, and displaying a table of contents using the LIST statement.

Without using any options, the LIST statement displays a list of all the folders at the top level of the directory tree. This is useful for a quick overview of the ODS document’s contents.

### Program 1.11: Creating a Summary Table of Contents

```
proc document name=mylib.quickstart;
list; * one line for each proc *
run;
quit;
```

### Output 1.4: High Level Overview of the Document

| Listing of: Mylib.Quickstart\ |
|---|
| Order by: Insertion |
| Number of levels: 1 |

| Obs | Path | Type |
|---|---|---|
| 1 | Contents#1 | Dir |
| 2 | Univariate#1 | Dir |
| 3 | Means#1 | Dir |
| 4 | Freq#1 | Dir |

The ODS document item store actually contains a complete directory structure, and there are multiple levels of directories in a typical one. To see the entire directory tree, use the LEVELS=ALL option, which shows all levels down to the procedure output level. The DETAILS option shows additional fields, such as when the output was created. For more information about the fields shown in the DETAILS statement, see Chapter 4, “Listing the Documents Using the DOCUMENT Procedure” as well as Chapter 10, “Working with Links” and Chapter 11, “Working with Templates.”

### Program 1.12: Creating a More Detailed Listing

```
proc document name=mylib.quickstart;
list /levels=all details;
quit;
```

Output 1.5 shows the results. Here are a few features worth noting. The listing shows every element that is stored in the document. The actual output that you would see if you replayed the document is listed as type TABLE. TABLE is one of several types of output objects that can be stored in the document. Each entry for a table also shows its size and its full path. The list also shows every directory and subdirectory, along with a descriptive label. If you look at the full path for an output object, such as observation #10, the last entry in the path is the ODS name of the object. You can see the familiar moments object along with the ExtremeObs that were featured in Program 1.10 and Program 1.8, respectively.

### Output 1.5: The Detailed Listing with All Levels Shown

| Obs | Path | Type | Size in Bytes | Label |
|---|---|---|---|---|
| 1 | \\Contents#1 | Dir | | The Contents Procedure |
| 2 | \\Contents#1\\DataSet#1 | Dir | | WORK.CARS |
| 3 | \\Contents#1\\DataSet#1\\Attributes#1 | Table | 716 | Attributes |
| 4 | \\Contents#1\\DataSet#1\\EngineHost#1 | Table | 563 | Engine/Host Information |
| 5 | \\Contents#1\\DataSet#1\\Variables#1 | Table | 557 | Variables |
| 6 | \\Contents#1\\DataSet#1\\Sortedby#1 | Table | 309 | Sortedby |
| 7 | \\Univariate#1 | Dir | | The Univariate Procedure |
| 8 | \\Univariate#1\\ByGroup#1 | Dir | | Origin=Asia Type=SUV |
| 9 | \\Univariate#1\\ByGroup#1\\MSRP#1 | Dir | | MSRP |
| 10 | \\Univariate#1\\ByGroup#1\\MSRP#1\\Moments#1 | Table | 613 | Moments |
| 11 | \\Univariate#1\\ByGroup#1\\MSRP#1\\BasicMeasures#1 | Table | 522 | Basic Measures of Location and Variability |
| 12 | \\Univariate#1\\ByGroup#1\\MSRP#1\\TestsForLocation#1 | Table | 574 | Tests For Location |
| 13 | \\Univariate#1\\ByGroup#1\\MSRP#1\\Quantiles#1 | Table | 597 | Quantiles |
| 14 | \\Univariate#1\\ByGroup#1\\MSRP#1\\ExtremeObs#1 | Table | 408 | Extreme Observations |

## Changing Titles and Footnotes

If you notice in the detailed listing, you see directories and output objects. Output objects include TABLE and GRAPH objects, although there are other kinds as well. Everything that is discussed for these two types of output carries over to the others. For the record, there are also the following types of output that can be stored in a document.

- REPORT
- CROSSTAB
- EQUATION

Output objects have their own titles and footnotes that can be changed with the OBTITLE and OBFOOTN statement. Program 1.13 shows how to change a title. Once changed, that title stays stored with the document until it is changed again. When you replay, the title that is stored with the object usually takes precedence over the active SAS title. (This behavior can be overruled. This is covered in Chapter 5, “The REPLAY Statement.” See the discussion on the ACTIVETITLE option.)

### Program 1.13: Changing a Title and Replaying It

```
proc document name=mylib.quickstart;
obtitle \Univariate\By Group #1\MSRP\#1Moments\#1 "Manufacturer's
Suggested Retail Price";
replay \Univariate\By Group #1\MSRP\#1Moments\#1;
run;
quit;
```

In this example, in order to get the object name into the statement, the author cut and pasted the pathname directly from the output window. Seeing how output objects can be rather long, it won’t surprise you to know that there are easier and shorter ways to specify output objects. However, cutting and pasting is reasonable if you are changing only one or two output objects at a time. Some of these other methods will be discussed in Chapter 6, “Managing Folders” and Chapter 7, “Customizing Output.” Output 1.6 shows the output with the new title in place.

![](img/5e72b5a251c4c39180ac865deb58499c_42_0.png)

## Using Folders

You can create your own folders and subfolders using the MAKE statement, and then instruct the DOCUMENT destination to save your output to your new directory. Program 1.14 shows the creation of a new directory, and saving output to it.

### Program 1.14: Saving Output to a User-created Directory

```
proc document name=mylib.quickstart;
make summaries;
run;
quit;
ods document name=mylib.quickstart dir=(path=summaries);
proc report nwd data=cars;
column origin type msrp;
define origin / group order=data;
define type / group order=data;
define msrp / analysis mean;
run;
ods document close;
/* now open the document for viewing */
proc document name=mylib.quickstart;
list summaries; /* omitting sequence no defaults to highest */
run;
quit;
```

Output 1.7 shows how the document now appears, with the summaries#1 directory and the output for the REPORT procedure inside that. There are three levels to this directory, and the actual table is at the third level. Sometimes you need to look carefully at the document produced so that you can find your output. It might be structured differently than you expect at first.

### Output 1.7: Showing Folder for REPORT Procedure Nested in Summaries#1

| Listing of: \MyLib.Quickstart\summaries#1 |
|---|
| Order by: Insertion |
| Number of levels: All |

| Obs | Path | Type | Size in Bytes | Label |
|---|---|---|---|---|
| 1 | \summaries#1\Report#1 | Dir | | The Report Procedure |
| 2 | \summaries#1\Report#1\Report#1 | Dir | | Detailed and/or summarized report |
| 3 | \summaries#1\Report#1\Report#1\Report#1 | Table | 1406 | |

If you want to replay the report, and only the report, any of the following three commands shown in Program 1.15 would help. Program 1.15 also features several statements used in the same DOCUMENT procedure call. Each is separated by a RUN statement. The second REPLAY statement omits the sequence number #1. If omitted, the sequence number will default to the most recent version of the output.

### Program 1.15: Replaying the Report

```
proc document name=mylib.quickstart;
replay summaries#1;
replay;
run;
replay Summaries#1\Report; /* Report becomes Report#1 */
run;
replay Summaries#1\Report#1\Report#1;
run;
quit;
```

When you are searching on the value of the path, the search is case sensitive. However, the pathname itself is case insensitive.

Thus, the following statement will still replay correctly.

```
replay summaries#1 report#1 report#1;
run;
```

By contrast, when you compare the _PATH_ variable to a string constant, as in Program 1.10, the string must match exactly, including case.
