Note: In order to use this function, you must have a file containing the coordinates of the U.S. ZIP codes. You can check if you have this file by running the following:

```
proc contents data=SASHELP.ZIPCODE;
run;
```

If you don't have the ZIP code file or want to be sure you have the latest version of the file, you can download a transport file containing the ZIP code information from the following Web site:

http://support.sas.com/rnd/datavisualization/maponline/html/misc.html.

Select Zipcode Dataset from the Name column to begin the download process. You must execute the CIMPORT procedure after you download and unzip the data set.

An example of how to use PROC CIMPORT is shown here:

```
proc cimport infile='c:\zipcodes\zipcode_jan09.cpt'
data=sashelp.zipcode;
run;
```

where zipcode_jan09.cpt was the name of the file downloaded from the SAS Web site.

# Examples

For these examples, zip1 = 08822 and zip2 = 78010.

| Function | Returns |
|---|---|
| ZIP CITYDISTANCE(ZIP1,ZIP2) | 1542.1 |
| ZIP CITYDISTANCE(08822,78010) | 1542.1 |
| ZIP CITYDISTANCE(78010,08822) | 1542.1 |