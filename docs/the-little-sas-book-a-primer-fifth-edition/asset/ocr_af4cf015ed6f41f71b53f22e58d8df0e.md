In this case, you get the lost-card note, and SAS prints the data values it read for the observation with the missing data. You can see from the log that SAS read eight records from the file but the SAS data set has only two observations. The incomplete observation was not included.

**Example** It is very common to get other messages along with the lost-card note. The invalid-data note is a common byproduct of the lost card. If the second line were missing from the temperature data, then you would get invalid data because SAS will try to read Miami FL as the record high and low for Nome AK.

```
Nome AK
88 29
Miami FL
90 75
97 65
Raleigh NC
88 68
105 50
```

Here is the SAS log showing the invalid-data note:

```
NOTE: Invalid data for RecordHigh in line 3 1-5.
NOTE: Invalid data for RecordLow in line 3 7-8.
RULE: ----+----1----+----2----+----3----+----4----+----5----+----6----+7
3
City=Nome State=AK NormalHigh=88 NormalLow=29 RecordHigh=. RecordLow=.
_ERROR_=1 _N_=1
```

**Example** In addition to getting the lost-card note, it is also common to get a note indicating that the INPUT statement reached past the end of a line. If you forgot the last number in the file, as in the following example, then you would get these two notes together:

```
Nome AK
55 44
88 29
Miami FL
90 75
97 65
Raleigh NC
88 68
105
```

When a program uses list input, SAS will try to go to the next line to get the data for the last variable. Since there isn't another line of data, you get the lost-card note.

```
NOTE: LOST CARD.
City=Raleigh State=NC NormalHigh=88 NormalLow=68 RecordHigh=105 RecordLow=. _ERROR_=1 _N_=3
NOTE: 9 records were read from the infile
'C:\MyRawData\Temp3.dat',
The minimum record length was 3,
The maximum record length was 10.
NOTE: SAS went to a new line when INPUT statement reached past the end of a line.
NOTE: The data set WORK.HIGHLOW has 2 observations and 6 variables.
```