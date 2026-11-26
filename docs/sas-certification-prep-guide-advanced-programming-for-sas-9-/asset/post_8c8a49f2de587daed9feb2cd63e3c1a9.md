
```stata
data work.revenue;
do x = 8, 9, 10;
    readfile = compress("c:\data\month" || put(x,2,1) || ".dat", ' ');
    do until (lastobs);
        infile temp filevar=readfile end=lastobs;
    input Date : date7. Location $
    Sales : dollar10.2;
    output;
    end;
end;
stop;
run;
```

| When x= | readfile= |
|---|---|
| 8 | month8 dat |
| 9 | month9 dat |
| 10 | month10.dat |

| When x= | readfile= |
|---|---|
| 8 | c:\data\month8 dat |
| 9 | c:\data\month9 dat |
| 10 | c:\data\month10.dat |

| When x= | readfile= |
|---|---|
| 8 | c:\data\month 8.dat |
| 9 | c:\data\month 9.dat |
| 10 | c:\data\month10.dat |

| When x= | readfile= |
|---|---|
| 8 | month8 |
| 9 | month9 |
| 10 | month10 |

4 If the current date is March 30, 2003, which table correctly shows the corresponding values of the variables y1, y2, y3, and nextfile?

```stata
data work.quarter (drop=monthnum midmon lastmon) ;
y3=year(today());
y2=y3-1;
y1=y3-2;
do i = y3, y2, y1;
    nextfile="c:\data\Y" || put(i,4,.) || ".dat";
    do until (lastobs);
        infile temp filevar=nextfile end=lastobs;
        input Flight $ Origin $ Dest $
        Date : date9.;
        output;
    end;
stop;
run;
```

| When i= | nextfile= |
|---|---|
| y1 | 'c:\data\Y2001.dat' |
| y2 | 'c:\data\Y2002.dat' |
| y3 | 'c:\data\Y2003.dat' |

| When i= | nextfile= |
|---|---|
| y1 | Y2001.dat |
| y2 | Y2002.dat |
| y3 | Y2003.dat |

| When i= | nextfile= |
|---|---|
| y1 | 'c:\data\Y2003.dat' |
| y2 | 'c:\data\Y2002.dat' |
| y3 | 'c:\data\Y2001.dat' |

| When i= | nextfile= |
|---|---|
| y1 | 'c:\data\y3.dat' |
| y2 | 'c:\data\y2.dat' |
| y3 | 'c:\data\y1.dat' |

5. What happens when SAS processes the last data record in an input file?
a. The END= variable is set to 1.
b. The END= variable is set to 0.
c. The END= variable is set to the number of records in the input file.
d. The END= variable is written to the SAS data set.

6. Which program appends Work.London to Work.Flights?

## Data Set Description for Work.London

## Data Set Description for Work.Flights

| Variable | Type | Length |
|---|---|---|
| FlightNum | char | 4 |
| Destination | char | 3 |
| Departure | num | 8 |
| Gate | char | 2 |

| Variable | Type | Length |
|---|---|---|
| FlightNum | char | 4 |
| Destination | char | 3 |
| Departure | num | 8 |
| Gate | char | 2 |

- a. proc append base=work.london
   data=work.flights;
   run;
- b. proc append data=work.london
   base=work.flights;
   run;
- c. proc append data=work.london work.flights;
   run;
- d. proc append data=work.flights work.london;
   run;

7. What happens when the following program is submitted?

```
proc append base=staff.marketing
data=staff.sales force;
run;
```

## Data Set Description for Staff.Marketing

## Data Set Description for Staff.Sales

| Variable | Type | Length |
|---|---|---|
| LastName | char | 12 |
| FirstName | char | 10 |
| EmpID | char | 5 |
| Office | char | 4 |
| Phone | char | 12 |

| Variable | Type | Length |
|---|---|---|
| LastName | char | 20 |
| FirstName | char | 10 |
| EmpID | char | 5 |
| Office | char | 4 |
| Phone | char | 12 |

- a. The length of LastName is converted to 20 in Staff.Marketing.
- b. LastName is dropped from Staff.Marketing.
- c. Missing values are assigned to LastName observations that are read in from Staff.Sales.
- d. Some of the values of LastName might be truncated in the observations that are read in from Staff.Sales.

8. Which program appends Work.April to Work.Y2003?

Data Set Description for Work.Y2003

| Variable | Type | Length |
|---|---|---|
| FlightNum | num | 8 |
| FirstClass | num | 8 |
| BusinessClass | num | 8 |
| Coach | num | 8 |

Data Set Description for Work.April

| Variable | Type | Length |
|---|---|---|
| FlightNum | char | 4 |
| FirstClass | num | 8 |
| BusinessClass | num | 8 |
| Coach | num | 8 |

- a. proc append base=work.y2003 data=work.april;
   run;
- b. proc append base=work.april data=work.y2003 force;
   run;
- c. proc append base=work.y2003 data=work.april force;
   run;
- d. proc append base=work.april data=work.y2003;
   run;

9. What happens when the SAS data set Work.NewHires is appended to the SAS data set Work.Employees using PROC APPEND?

Data Set Description for Work.Employees

| Variable | Type | Length |
|---|---|---|
| Division | num | 8 |
| EmpID | num | 8 |
| Name | char | 20 |
| Room | char | 5 |
| Extension | num | 8 |

Data Set Description for Work.NewHires

| Variable | Type | Length |
|---|---|---|
| Division | num | 8 |
| EmpID | num | 8 |
| Name | char | 20 |
| Extension | num | 8 |

- a. Missing values are assigned to Room for the observations that are read in from Work.NewHires.
- b. Missing values are assigned to Room for all of the observations in Work.Employees.
- c. Room is dropped from Work.Employees.
- d. The values of Name are truncated in the observations that are read in from Work.NewHires.

10. You do not need to use the FORCE option with PROC APPEND when

- a. the DATA= data set contains variables that are not in the BASE= data set.
- b. the BASE= data set contains variables that are not in the DATA= data set.
- c. the variables in the DATA= data set are longer than the corresponding variables in the BASE= data set.
- d. the variables in the DATA= data set have a different type than the corresponding variables in the BASE= data set.

## Chapter 15 Combining Data Horizontally

- Overview .................................................... 534
- Introduction .............................................. 534
- Objectives ................................................ 535
- Prerequisites ............................................. 535

- Reviewing Terminology ................................... 535
- Overview .................................................... 535
- Relationships between Input Data Sources ................ 537

- Working with Lookup Values Outside of SAS Data Sets .... 539
- Overview .................................................... 539
- The IF-THEN/ELSE Statement .............................. 539
- Example: Using the IF-THEN/ELSE Statement to Combine Data . 539
- SAS Arrays .................................................. 540
- Example: Using the ARRAY Statement to Combine Data ...... 540
- User-Defined SAS Formats .................................. 540
- Example: Using the FORMAT Procedure to Combine Data ..... 541

- Combining Data with the DATA Step Match-Merge ........... 541
- The DATA Step Match-Merge ............................... 541
- Working with Multiple Lookup Tables ..................... 542
- Example ..................................................... 543

- Using PROC SQL to Join Data ............................. 545
- The SQL Procedure ......................................... 545
- Example: Working with Multiple Lookup Tables ............ 545

- Comparing DATA Step Match-Merges and PROC SQL Joins ..... 546
- Overview .................................................... 546
- Examples .................................................... 547
- DATA Step Match-Merge ................................... 550
- Execution of a DATA Step Match-Merge .................... 550
- PROC SQL Join ............................................. 551
- Execution of a PROC SQL Join ............................ 551
- Example: Combining Data from a Many-to-Many Match ....... 552
- Using Multiple SET Statements ........................... 554
- Example: Using Multiple SET Statements with a Many-to-Many Match . 554

- Combining Summary Data and Detail Data .................. 555
- Overview .................................................... 555
- The MEANS Procedure ....................................... 556
- Example ..................................................... 557
- Example ..................................................... 558
- The Sum Statement ......................................... 559
