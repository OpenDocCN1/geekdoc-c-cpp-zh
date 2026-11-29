The following program uses INFILE and INPUT statements to read the data and put them in a permanent SAS data set named GOLF in the MySASLib directory on the C drive (Windows):

```
```
LIBNAME travel 'c:\\MySASLib';
DATA travel.golf;
   INFILE 'c:\\MyRawData\\Golf.dat';
   INPUT CourseName $18. NumberOfHoles Par Yardage GreenFees;
RUN;
```
```

Now suppose your office mate needs that information, but she wants it in a Microsoft Excel file. The following program writes a Microsoft Excel file from the SAS data set GOLF:

```
```
LIBNAME travel 'c:\\MySASLib';
* Create Microsoft Excel file;
PROC EXPORT DATA=travel.golf OUTFILE = 'c:\\MyExcel\\Golf.xls' DBMS=EXCEL
REPLACE;
RUN;
```
```

Here is what the Microsoft Excel file looks like. Notice that the name of the sheet is the same as the name of the SAS data set.

![](bbox=[0.288, 0.432, 0.729, 0.564])

If you have user-defined formats which have been associated with variables, only the unformatted values will be exported to Excel. The FORMAT statement is not supported in the EXPORT procedure.

¹ The XLSX identifier is available for the EXPORT procedure starting with SAS version 9.3M1.