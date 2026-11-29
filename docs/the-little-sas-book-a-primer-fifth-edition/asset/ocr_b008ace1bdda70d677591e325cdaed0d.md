The following program produces two pieces of output: one from PROC MEANS and one from PROC PRINT. There are three ODS statements in the program: one to open the RTF file, one to turn off procedure titles, and one to close the RTF file.

```
    * Create an RTF file;
    ODS RTF FILE = 'c:\MyRTFFiles\Marine.rtf' BODYTITLE STARTPAGE = NO;
    ODS NOPROCTITLE;
    DATA marine;
       INFILE 'c:\MyRawData\Lengths8.dat';
       INPUT Name $ Family $ Length @@;
    RUN;
    PROC MEANS DATA = marine MEAN MIN MAX;
       CLASS Family;
       TITLE 'Whales and Sharks';
    RUN;
    PROC PRINT DATA = marine;
    RUN;
    * Close the RTF file;
    ODS RTF CLOSE;
```

Here is what the Marine.rtf file looks like when viewed in Microsoft Word. Because the BODYTITLE option was specified, the titles appear with the tables instead of in a Word header. The STARTPAGE=NO option told SAS not to insert a page break between the two tables. Since no style was specified, SAS used the default style, RTF.

![](bbox=[0.28, 0.47, 0.78, 0.8])

2 If you have the system option DTRESET turned on and you use the SASDATE option, then SAS will use the date and time when the program ran instead of when SAS started.