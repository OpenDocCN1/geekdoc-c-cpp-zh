```
d. proc print data=sasuser.revenue;
where origin='RDU' or flightid='TA03400';
run;
```

Correct answer: b

An index can improve the efficiency with which SAS is able to access certain observations in a data set. However, an index is not always useful. SAS will not use an index to process subsetting IF statements, or other statements that SAS determines might be more efficiently processed without an index.

# Chapter 14: Combining Data Vertically

1. Which of the following statements associates the fileref OnSale with the raw data files London.dat, Paris.dat, and Zurich.dat? The files are stored in the C:\Routes\New directory in the Windows operating environment.

```
filename onsale ('c:\routes\new\london.dat',
 'c:\routes\new\paris.dat',
 'c:\routes\new\zurich.dat');
```

```
filename onsale 'c:\routes\new\london.dat'
 'c:\routes\new\paris.dat'
 'c:\routes\new\zurich.dat';
```

```
filename onsale ('c:\routes\new\london.dat'
 'c:\routes\new\paris.dat'
 'c:\routes\new\zurich.dat');
```

```
filename onsale 'c:\routes\new\london.dat
 c:\routes\new\paris.dat
 c:\routes\new\zurich.dat';
```

Correct answer: c

When a FILENAME statement is used to assign a fileref to multiple raw data files, the list of files must be enclosed in a single set of parentheses. Each filename specified must be enclosed in quotation marks.

2. Which of the following statements is true?

a. The FILEVAR= option can be used to dynamically change the currently opened input file to a new physical file.

b. The FILEVAR= variable is not written to the data set.

c. The FILEVAR= variable must contain a character string that is a physical filename.

d. all of the above

Correct answer: d

The FILEVAR= option enables you to dynamically change the currently opened input file to a new input file. The FILEVAR= variable must contain a character