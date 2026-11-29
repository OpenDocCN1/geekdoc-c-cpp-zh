For each home game they have the following information: name of opposing team, number of onion ring sales at the concession stands and in the bleachers, the number of hits for each team, and the final score for each team. The following is a sample of the data file named OnionRing.dat. For your reference, a column ruler showing the column numbers has been placed above the data:

```
```
----+----1----+----2----+----3----+----4
Columbia Peaches     35  67   1  10   2   1
Plains Peanuts      210      2   5   0   2
Gilroy Garlics      151035 12  11   7   6
Sacramento Tomatoes 124  85  15   4   9   1
```
```

Notice that the data file has the following characteristics, all making it a prime candidate for column input. All the values line up in columns, the team names have embedded blanks, missing values are blank, and in one case there is not a space between data values. (Those Gilroy Garlics fans must really love onion rings.)

The following program shows how to read these data using column input:

```
```sas
* Create a SAS data set named sales;
* Read the data file OnionRing.dat using column input;
DATA sales;
   INFILE 'c:\\MyRawData\\OnionRing.dat';
   INPUT VisitingTeam $ 1-20 ConcessionSales 21-24 BleacherSales 25-28
         OurHits 29-31 TheirHits 32-34 OurRuns 35-37 TheirRuns 38-40;
RUN;
* Print the data to make sure the file was read correctly;
PROC PRINT DATA = sales;
   TITLE 'SAS Data Set Sales';
RUN;
```
```

The variable VisitingTeam is character (indicated by a $) and reads the visiting team's name in columns 1 through 20. The variables ConcessionSales and BleacherSales read the concession and bleacher sales in columns 21 through 24 and 25 through 28, respectively. The number of hits for the home team, OurHits, and the visiting team, TheirHits, are read in columns 29 through 31 and 32 through 34, respectively. The number of runs for the home team, OurRuns, is read in columns 35 through 37, while the number of runs for the visiting team, TheirRuns, is read in columns 38 through 40.

Here are the results of the PRINT procedure. You can also use Viewtable to view the data.

# SAS Data Set Sales

| Obs | VisitingTeam | ConcessionSales | BleacherSales | OurHits | TheirHits | OurRuns | TheirRuns |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Columbia Peaches | 35 | 67 | 1 | 10 | 2 | 1 |
| 2 | Plains Peanuts | 210 | . | 2 | 5 | 0 | 2 |
| 3 | Gilroy Garlics | 15 | 1035 | 12 | 11 | 7 | 6 |
| 4 | Sacramento Tomatoes | 124 | 85 | 15 | 4 | 9 | 1 |