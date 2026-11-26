
## Using System Options to Specify Observations

SAS system options set the preferences for a SAS session. You can use the FIRSTOBS= and OBS= options in an OPTIONS statement to specify the observations to process from SAS data sets.

Specify either or both of these options as needed:

- FIRSTOBS= starts processing at a specific observation.
- OBS= stops processing after a specific observation.

Note: Using FIRSTOBS= and OBS= together processes a specific group of observations.

Syntax, FIRSTOBS=, and OBS= options in an OPTIONS statement:

```
FIRSTOBS=n
OBS=n
```

n is a positive integer. For FIRSTOBS=, n specifies the number of the first observation to process. For OBS=, n specifies the number of the last observation to process. By default, FIRSTOBS=1. The default value for OBS= is MAX, which is the largest signed, 8-byte integer that is representable in your operating environment. The number can vary depending on your operating system.

To reset the number of the last observation to process, you can specify OBS=MAX in the OPTIONS statement.

```
options obs=max;
```

This instructs any subsequent SAS programs in the SAS session to process through the last observation in the data set that is being read.

CAUTION:
Each of these options applies to every input data set that is used in a program or a SAS process because a system option sets the preference for the SAS session.

### Examples: FIRSTOBS= and OBS= Options

The following examples use the data set Cert.Heart, which contains 20 observations and 8 variables.

### Example Code 2 Using the FIRSTOBS= Option

```
options firstobs=10; /* 12 */
proc print data=cert.heart; /* 12 */
run;
```

- 1. Use the OPTIONS statement to specify the FIRSTOBS= option. In this example, the FIRSTOBS=10 option enables SAS to read the 10th observation of the data set first and read through the last observation.
- 2. A total of 11 observations are printed using the PROC PRINT step.

Here is the output:

### Figure 6.6 PROC PRINT Output with FIRSTOBS=10

| Obs | Patient | Sex | Survive | Shock | Arterial | Heart | Cardiac | Urinary |
|---|---|---|---|---|---|---|---|---|
| 10 | 509 | 2 | SURV | OTHER | 79 | 84 | 256 | 90 |
| 11 | 742 | 1 | DIED | HYPOVOL | 100 | 54 | 135 | 0 |
| 12 | 609 | 2 | DIED | NONSHOCK | 93 | 101 | 260 | 90 |
| 13 | 318 | 2 | DIED | OTHER | 72 | 81 | 410 | 405 |
| 14 | 412 | 1 | SURV | BACTER | 61 | 87 | 296 | 44 |
| 15 | 601 | 1 | DIED | BACTER | 84 | 101 | 260 | 377 |
| 16 | 402 | 1 | SURV | CARDIO | 88 | 137 | 312 | 75 |
| 17 | 98 | 2 | SURV | CARDIO | 84 | 87 | 260 | 377 |
| 18 | 4 | 1 | SURV | HYPOVOL | 81 | 149 | 406 | 200 |
| 19 | 50 | 2 | SURV | HYPOVOL | 72 | 111 | 332 | 12 |
| 20 | 2 | 2 | DIED | OTHER | 101 | 114 | 424 | 97 |

You can specify the FIRSTOBS= and OBS= options together. In the following example, SAS reads only through the 10th observation.

### Example Code 3 Using the FIRSTOBS= and OBS= Options

```
options firstobs=1 obs=10; /* */;
proc print data=cert.heart; /* */;
run;
```

- 1. The FIRSTOBS=1 option resets the FIRSTOBS= option to the default value. The default value reads the first observation in the data set. When you specify OBS=10 in the OPTIONS statement, SAS reads through the 10th observation.
- 2. A total of 10 observations are printed using the PROC PRINT step.

Here is the output:

### Figure 6.7 PROC PRINT Output with FIRSTOBS=1 and Obs=10

| Obs | Patient | Sex | Survive | Shock | Arterial | Heart | Cardiac | Urinary |
|---|---|---|---|---|---|---|---|---|
| 1 | 203 | 1 | SURV | NONSHOCK | 88 | 95 | 66 | 110 |
| 2 | 54 | 1 | DIED | HYPOVOL | 83 | 183 | 95 | 0 |
| 3 | 664 | 2 | SURV | CARDIO | 72 | 111 | 332 | 12 |
| 4 | 210 | 2 | DIED | BACTER | 74 | 97 | 369 | 0 |
| 5 | 101 | 2 | DIED | NEURO | 80 | 130 | 291 | 0 |
| 6 | 102 | 2 | SURV | OTHER | 87 | 107 | 471 | 65 |
| 7 | 529 | 1 | DIED | CARDIO | 103 | 106 | 217 | 15 |
| 8 | 524 | 2 | DIED | CARDIO | 145 | 99 | 156 | 10 |
| 9 | 426 | 1 | SURV | OTHER | 68 | 77 | 410 | 75 |
| 10 | 509 | 2 | SURV | OTHER | 79 | 84 | 256 | 90 |

You can also combine FIRSTOBS= and OBS= to process observations in the middle of the data set.

### Example Code 4 Processing Middle Observations of a Data Set

```
options firstobs=10 obs=15; /* ... */;
proc print data=cert.heart; /* ... */;
run;
```

- 1. When you set FIRSTOBS=10 and OBS=15, the program processes only observations 10 through 15.
- 2. A total of six observations are printed using the PROC PRINT step.

Here is the output:

### Figure 6.8 PROC PRINT Output with FIRSTOBS=10 and Obs=15

| Obs | Patient | Sex | Survive | Shock | Arterial | Heart | Cardiac | Urinary |
|---|---|---|---|---|---|---|---|---|
| 10 | 509 | 2 | SURV | OTHER | 79 | 84 | 256 | 90 |
| 11 | 742 | 1 | DIED | HYPOVOL | 100 | 54 | 135 | 0 |
| 12 | 609 | 2 | DIED | NONSHOCK | 93 | 101 | 260 | 90 |
| 13 | 318 | 2 | DIED | OTHER | 72 | 81 | 410 | 405 |
| 14 | 412 | 1 | SURV | BACTER | 61 | 87 | 296 | 44 |
| 15 | 601 | 1 | DIED | BACTER | 84 | 101 | 260 | 377 |

## Using FIRSTOBS= and OBS= for Specific Data Sets

Using the FIRSTOBS= or OBS= system options determines the first or last observation, respectively, that is read for all steps for the duration of your current SAS session or until you change the setting. However, you can still do the following:

- override these options for a given data set
- apply these options to a specific data set only

To affect any single file, use FIRSTOBS= or OBS= as data set options instead of using them as system options. You specify data set options in parentheses immediately following the input data set name.

> TIP A FIRSTOBS= or OBS= specification from a data set option overrides the corresponding FIRSTOBS= or OBS= system option, but only for that DATA step.

### Example: FIRSTOBS= and OBS= as Data Set Options

As shown in the following example, this program processes only observations 10 through 15, for a total of 6 observations:

```
options firstobs=10 obs=15;
proc print data=clinic.heart;
run;
```

You can create the same output by specifying FIRSTOBS= and OBS= as data set options, as follows. The data set options override the system options for this instance only.

```
options firstobs=10 obs=15;
proc print data=clinic.heart(firstobs=20 obs=30);
run;
```

To specify FIRSTOBS= or OBS= for this program only, you could omit the OPTIONS statement altogether and simply use the data set options.

## Sorting Data

### The SORT Procedure

By default, PROC PRINT lists observations in the order in which they appear in your data set. To sort your report based on values of a variable, you must use PROC SORT to sort your data before using the PRINT procedure to create reports from the data.

The SORT procedure does the following:

- rearranges the observations in a SAS data set
- creates a new SAS data set that contains the rearranged observations
- replaces the original SAS data set by default
- can sort on multiple variables
- can sort in ascending or descending order
- treats missing values as the smallest possible values

Note: PROC SORT does not generate printed output.

Syntax, PROC SORT step:

```
PROC SORT DATA=SAS-data-set <OUT=SAS-data-set>;
BY <DESCENDING> BY-variable(s);
RUN;
```

- The DATA= option specifies the data set to be read.
- The OUT= option creates an output data set that contains the data in sorted order.
- BY-variable(s) in the required BY statement specifies one or more variables whose values are used to sort the data.
- The DESCENDING option in the BY statement sorts observations in descending order. If you have more than one variable in the BY statement, DESCENDING applies only to the variable that immediately follows it.

CAUTION:
If you do not use the OUT= option, PROC SORT overwrites the data set that is specified in the DATA= option.

### Example: PROC SORT

```
proc sort data=cert.admit out=work.wgtadmit;
by weight age;
run;
proc print data=work.wgtadmit;
var weight age height fee;
where age>30;
run;
```

- 1. The PROC SORT step sorts the permanent SAS data set Cert.Admit by the values of the variable Age within the values of the variable Weight. The OUT= option creates the temporary SAS data set Wgtadmit.
- 2. The PROC PRINT step prints a subset of the Wgtadmit data set.
- 3. The VAR statement selects only the variables Weight, Age, Height, and Fee to print in the output.
- 4. The WHERE statement subsets the data by printing only those observations where the values of Age are greater than 30.

The report displays observations in ascending order of Age within Weight.

### Figure 6.9 Observations Displayed in Ascending Order of Age within Weight

### The SAS System

| Obs | Weight | Age | Height | Fee |
|---|---|---|---|---|
| 2 | 123 | 31 | 61 | 149.75 |
| 3 | 123 | 43 | 65 | 124.80 |
| 4 | 137 | 43 | 63 | 149.75 |
| 6 | 140 | 44 | 66 | 149.75 |
| 7 | 141 | 41 | 67 | 149.75 |
| 9 | 151 | 32 | 67 | 149.75 |
| 10 | 152 | 34 | 66 | 124.80 |
| 11 | 154 | 34 | 73 | 124.80 |
| 12 | 158 | 51 | 71 | 124.80 |
| 13 | 163 | 40 | 69 | 124.80 |
| 15 | 172 | 49 | 64 | 124.80 |
| 16 | 173 | 35 | 70 | 149.75 |
| 17 | 173 | 47 | 72 | 124.80 |
| 18 | 183 | 54 | 71 | 149.75 |
| 20 | 191 | 60 | 71 | 149.75 |

Adding the DESCENDING option to the BY statement sorts observations in ascending order of age within descending order of weight. Notice that DESCENDING applies only to the variable Weight.

```
proc sort data=cert.admit out=work.wgtadmit;
by descending weight age;
run;
proc print data=work.wgtadmit;
var weight age height fee;
where age>30;
run;
