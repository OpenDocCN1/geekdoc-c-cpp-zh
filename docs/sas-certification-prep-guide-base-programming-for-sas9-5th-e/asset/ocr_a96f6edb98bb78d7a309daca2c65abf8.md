d. getnames=yes;

# 6. Which of the following is referencing a fully qualified single external file?

```
filename workbook 'C:\certdata\class1.csv';
proc import datafile=workbook.class
dbms=csv
out=class1
replace
getnames=yes;
run;
```

```
filename workbook 'C:\certdata\workbook.txt';
proc import datafile=workbook
dbms=dlm
out=workbook
replace
getnames=yes;
run;
```

```
filename workbook 'C:\certdata\workbook.txt';
proc import datafile=class01
dbms=dlm
out=class01work
replace
getnames=yes;
run;
```

d. all of the above.

# 7. What does the SAS/ACCESS LIBNAME statement reference?

+   a. a SAS library

+   b. a tab-delimited text file

+   c. a Microsoft Excel workbook

+   d. a comma-delimited file

# 8. Which delimited input file can be imported using PROC IMPORT?

```
Name######Gender######Age
Joyce######F######6111
Thomas######M######6111
Jane######F######4412
Louise######F######2412
James######M######4412
John######M######4412
Robert######M######6112
Alice######F######2413
```

```
"Africa", "Boot", "Addis Ababa", "12", "$29,761", "$191,821", "$769"
"Asia", "Boot", "Bangkok", "1", "$1,996", "$9,576", "$80"
"Canada", "Boot", "Calgary", "8", "$17,720", "$63,280", "$472"
"Eastern Europe", "Boot", "Budapest", "22", "$74,102", "$317,515", "$3,341"
"Middle East", "Boot", "Al-Khobar", "10", "$15,062", "$44,658", "$765"
"Pacific", "Boot", "Auckland", "12", "$20,141", "$97,919", "$962"
"South America", "Boot", "Bogota", "19", "$15,312", "$35,805", "$1,229"
"United States", "Boot", "Chicago", "16", "$82,483", "$305,061", "$3,735"
"Western Europe", "Boot", "Copenhagen", "2", "$1,663", "$4,657", "$129"
```