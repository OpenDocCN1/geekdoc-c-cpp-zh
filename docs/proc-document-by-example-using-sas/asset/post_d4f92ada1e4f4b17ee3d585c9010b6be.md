
## Replaying Output

Program 1.4 represents the shortest, yet most useful example of PROC DOCUMENT usage. All the DOCUMENT procedure really comes down to is this basic syntax:

```
proc document name=replay;run; quit;
```

The rest is just details. In this section, remember that all calls to the DOCUMENT procedure must include the NAME= argument.

## Remember to Use RUN Statements!

Another important aspect of using the DOCUMENT procedure should be brought up before you start: The RUN statement is very important. Furthermore, like other interactive procedures such as the SQL procedure and the REG procedure, the DOCUMENT procedure must be terminated by a QUIT statement.

```
Program 1.4: Replaying the Output to the HTML Destination
ods html file="program_1_4.html";
proc document name=myLib.quickstart;
replay;
run;
quit;
ods html close;
```

The output is shown as Output 1.1. Once your output is saved to the document, you can print it out as many times as you want, in whatever form you want.

## Output 1.1: Replaying Output as HTML

![](img/5e72b5a251c4c39180ac865deb58499c_36_0.png)

Program 1.5 sends the same output as Program 1.4, but to a PDF file.

```
Program 1.5: Replaying the Output to a PDF File
ods pdf file="program1_5.pdf";
proc document name=mylib.quickstart;
replay;
run;
quit;
ods pdf close;
```

Output 1.2 shows the same output, but in PDF. Notice how you didn't have to re-run your original code (Program 1.1) to create a presentation of this same output in a different file format.

## Output 1.2: PDF Output Excerpt

The UNIVARIATE Procedure
Variable: MSRP
Origin=Asia Type=SUV

| | Moments | | |
|---|---|---|---|
| N | 25 | Sum Weights | 25 |
| Mean | 29569 | Sum Observations | 739225 |
| Std Deviation | 11842.546 | Variance | 14024595 |
| Skewness | 1.51941545 | Kurtosis | 2.366336 |
| Uncorrected SS | 25224E10 | Corrected SS | 3365901476 |
| Coeff Variation | 40.050546 | Std Error Mean | 2368.50919 |

Basic Statistical Measures

| Location | | Variability | |
|---|---|---|---|
| Mean | 29569.00 | Std Deviation | 11843 |
| Median | 27566.00 | Variance | 140245895 |
| Mode | | Range | 47637 |
| | | Interquartile Range | 13391 |

Tests for Location: Mu0=0

| Test | Statistic | | p Value |
|---|---|---|---|
| Student's t | t | 12.4922 | Pr > \|t\| <.0001 |
| Sign | M | 12.5 | Pr >= \|M\| <.0001 |
| Signed Rank S | S | 162.5 | Pr >= \|S\| <.0001 |

You can also replay your output in a different style, as demonstrated by Program 1.6. A complete list of styles that are shipped with SAS 9.3 is given in the appendix. You can also write your own styles, and they will work with the REPLAY statement, but writing custom styles is beyond the scope of this book.

## Program 1.6: Replaying the Output in a Different Style

```
ods html file="fancy.html" style=rsvp;
proc document name=mylib.quickstart;
replay;
run;
quit;
```

With the exception of being in a different font, with different background colors, this is the same output as Program 1.5, so it is not illustrated. Printing the same output to different destinations and different styles is the raison-d'être of the DOCUMENT procedure.

## Subsetting Output

Being able to replay your output in different formats is powerful, but the amount of output on even a medium-sized project might grow to be quite large. You need a way to replay only what you need. Program 1.7 shows how to replay only the output from the UNIVARIATE procedure.

Program 1.8 demonstrates a simple version of the WHERE= clause to exclude output from your presentations. WHERE= clauses are covered in more detail in Chapter 4, “Listing Documents Using the DOCUMENT Procedure,” as well as in Chapter 5, “The REPLAY Statement.”

Output is stored in the document by each SAS procedure. Each procedure is stored in a folder named for the procedure. If there is one folder per procedure, and there is one name per folder, you might wonder if you can have more than one folder with the same procedure name in the same document. SAS will keep them separate for you through an automatic sequence numbering system. The characters #1 after univariate refer to the first folder named univariate. In this case, it is the only one. If there were more, you would refer to those outputs as univariate/2, univariate/3, and so on.

```
Program 1.7: Restricting the Replay to Include Only UNIVARIATE Procedure Output
ods html file="program_1.7.html" style=statdoc;
proc document name=myLib.quickstart;
replay univariate/1;
run;
quit;
ods html close;
```

Not only can you restrict your output to a particular procedure, but you can also remove specific tables from your output. In Program 1.8, the Extreme Observations tables are not displayed in the replay of the document. They were excluded because, although useful to SAS programmers, they might not be useful in a report that is presented to clients.

Subsetting output is done through WHERE= options, which work the same way as they do for the WHERE= options in the DATA step. One way among several to subset output from the DOCUMENT procedure is to use special document variables. This quick-start guide will discuss one such variable. You can search the document based on the value of _labelpath_, one of many special document variables. These special variables are covered in Chapter 4. The characters ?^ mean does not contain.

```
Program 1.8: Excluding Extreme Observation Output
ods html file="program_1.8.html" style=statdoc;
proc document name=myLib.quickstart;
replay univariate(where=(_labelpath_ ?^ 'Extreme Observations'));
run;
quit;
ods html close;
```

The output for Program 1.8 is the same as Output 1.7, except that the Extreme Observations tables are not present. If you created output using BY-group variables, you can also use those variables to subset output, as shown in Program 1.9. BY-group variables do not require the underscore, since they are ordinary data set variables.

```
Program 1.9: Replaying Output Using BY-Group Variables
ods html file="program_1.9.html" style=statdoc;
proc document name=myLib.quickstart;
replay univariate(where=(origin='Asia'));
run;
quit;
ods html close;
```

As with the standard WHERE= option, clauses can be combined using logical operators such as AND, OR, and NOT. Program 1.10 presents one last version of WHERE options, and brings in one more special document variable: the _Name_ variable. Every ODS object has a name, and you will learn more about how to remember the names of your output in Chapter 2, “The ODS DOCUMENT Destination.” The two objects that are the focus of this quick-start guide are ExtremeObs from Program 1.8, and Moments, which is demonstrated in Program 1.10.

## The ? operator means contains.

```
Program 1.10: Subsetting with Multiple Conditions
ods html file="program_1.10.html" style=htmlblue;
proc document name=mylib.quickstart;
replay univariate(where=(_labelpath_ ? 'MPG' and _name_ = 'Moments' and
type='SUV'));
run;
quit;
ods html close;
```

This is a good place to step back and see what you’ve accomplished with the DOCUMENT procedure. Output 1.3 consists of several versions of the same table, the moments table. Because all of the tables have the same structure, it is easy to review them as a group. It’s very powerful to have the ability to save output in the SAS default order, yet replay any selection of that output based on what is important to you. This is quite a powerful feature of the DOCUMENT procedure. By using subsetting with WHERE= statements, you can now create outputs that would be quite challenging to produce without the DOCUMENT procedure. Finally, since the original output stored in the document has not changed, you can replay it in a different order next time.

Output 1.3 shows the output from the UNIVARIATE procedure, but only for MPG_HIGHWAY and MPG_CITY, and only the moments table.

## Output 1.3: Highway and City Gas Mileage Output

| The SAS System | | | | The SAS System | | | |
|---|---|---|---|---|---|---|---|
| The UNIVARIATE Procedure | | | | The UNIVARIATE Procedure | | | |
| Variable: MPG_City (MPG (City)) | | | | Variable: MPG_Highway (MPG (Highway)) | | | |
| Origin=Asia Type=SUV | | | | Origin=Asia Type=SUV | | | |
| Moments | | | | Moments | | | |
| N | 25 | Sum Weights | 25 | N | 25 | Sum Weights | 25 |
| Mean | 17.32 | Sum Observations | 433 | Mean | 21.68 | Sum Observations | 542 |
| Std Deviation | 2.76465791 | Variance | 7.64333333 | Std Deviation | 3.0098339 | Variance | 9.06 |
| Skewness | 0.12662092 | Kurtosis | -0.8227381 | Skewness | 0.16534859 | Kurtosis | -0.8422186 |
| Uncorrected SS | 7683 | Corrected SS | 183.44 | Uncorrected SS | 11968 | Corrected SS | 217.44 |
| Coeff Variation | 15.9622281 | Std Error Mean | 0.55293158 | Coeff Variation | 13.8836872 | Std Error Mean | 0.60199568 |
