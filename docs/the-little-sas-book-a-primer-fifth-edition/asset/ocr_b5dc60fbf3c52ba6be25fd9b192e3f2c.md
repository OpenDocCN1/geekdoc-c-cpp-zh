# 6.2 Stacking Data Sets Using the SET Statement

![](bbox=[0.15, 0.21, 0.28, 0.34])

The SET statement with one SAS data set allows you to read and modify the data. With two or more data sets, in addition to reading and modifying the data, the SET statement concatenates or stacks the data sets one on top of the other. This is useful when you want to combine data sets with all or most of the same variables but different observations. You might, for example, have data from two different locations or data taken at two separate times, but you need the data together for analysis.

In a DATA step, first specify the name of the new SAS data set in the DATA statement, then list the names of the old data sets you want to combine in the SET statement:$^5$

```
```sas
DATA new-data-set;
  SET data-set-1 data-set-n;
```

```

The number of observations in the new data set will equal the sum of the number of observations in the old data sets. The order of observations is determined by the order of the list of old data sets. If one of the data sets has a variable not contained in the other data sets, then the observations from the other data sets will have missing values for that variable.

**Example** The Fun Times Amusement Park has two entrances where they collect data about their customers. The data file for the south entrance has an S (for south) followed by the customers' Fun Times pass numbers, the sizes of their parties, and their ages. The file for the north entrance has an N (for north), the same data as the south entrance, plus one more column for the parking lot where they left their cars (the south entrance has only one lot). The following shows samples of the two data files:

| Data for South Entrance | Data for North Entrance |
|---|---|
| S 43 3 27 | N 21 5 41 1 |
| S 44 3 24 | N 87 4 33 3 |
| S 45 3 2 | N 65 2 67 1 |
| | N 66 2 7 1 |


The first two parts of the following program read the raw data files for the south and north entrances into SAS data sets and print them to make sure they are correct. The third part combines the two SAS data sets using a SET statement. The same DATA step creates a new variable, AmountPaid, which tells how much each customer paid based on their age. This final data set is printed using PROC PRINT:

```
```sas
DATA southentrance;
  INFILE 'c:\MyRawData\South.dat';
  INPUT Entrance $ PassNumber PartySize Age;
  PROC PRINT DATA = southentrance;
    TITLE 'South Entrance Data';
  RUN;
DATA northentrance;
  INFILE 'c:\MyRawData\North.dat';
  INPUT Entrance $ PassNumber PartySize Age Lot;
  PROC PRINT DATA = northentrance;
    TITLE 'North Entrance Data';
  RUN;
```

```