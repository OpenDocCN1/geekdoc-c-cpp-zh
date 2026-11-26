# Program 1.43: Program to read a tab-delimited file

```
***Primary function: SCAN;

data read_tabs;
   infile 'c:\\books\\functions\\tab_file.txt' pad;
   input @1 String $20.;
   Length Middle $ 12;
   First = scan(String,1, ' ', 'h');
   Middle = scan(String,2, ' ', 'h');
   Last = scan(String,3, ' ', 'h');
   drop String;
run;

title "Listing of Data Set READS_TABS";
proc print data=read_tabs noobs;
run;
```

# Explanation

This program reads values separated by tab characters. Although you can use the INFILE option DLM='09'X (the ASCII hexadecimal value for a tab character, or '05'X for EBCDIC) to read this file, the SCAN function with the h modifier (horizontal tabs) provides an easy, alternate method. This method could be especially useful if you imported a file from another system, and individual values contained tabs or other non-printing white space characters.

| First | Middle | Last |
|---|---|---|
| Ron | P. | Cody |
| Ralph | Waldo | Emerson |
| Alfred | E. | Newman |

# Program 1.44: Alphabetical listing by last name when the name field contains first name, possibly middle initial, and last name

```
***Primary function: SCAN;

data first_last;
   input @1 Name $20.
      @21 Phone $13.;
   ***extract the last name from name;
   Last_name = scan(Name,-1,' '); /* scans from the right */
   datalines;
Jeff W. Snoker      (908)782-4382
```