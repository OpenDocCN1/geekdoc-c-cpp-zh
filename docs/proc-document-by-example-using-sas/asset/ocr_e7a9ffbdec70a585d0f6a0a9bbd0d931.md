# # The SETLABEL Statement

Now that you have learned how to navigate through a large document listing using WHERE statements, you have won only half the battle. The other half is remembering WHY the output was saved at all! SETLABEL can help you by giving you space to provide comments about why an output folder was created, or how one report’s output might differ from another’s.

The SETLABEL statement makes your lists easier to read by providing a descriptive label. Labels follow the same rules as labels in other areas of SAS. The limit on length is 256 characters.

The labels that are created by the SETLABEL statement can be used as input to the WHERE= option statements by using the _LABEL_ document variable.

The Syntax of the SETLABEL Statement

```
SETLABEL path quoted-string;
```

The quoted string can be either single or double quotes, so that you can use macro variable substitution, if you want.

Program 4.24 below assigns some more descriptive labels and displays a listing.

```
Program 4.24: Assigning Labels
ods html file='program4_24.html';
proc document name=mylib.firstdoc;
setlabel reg1 'Model is weight = height + error, by sex ';
setlabel reg2 'Same Model as Reg1 but includes all tables';
list / details _levels=1;
run;
ods html close;
```

+   1 You must use the DETAILS option to see labels in listings. For brevity, some columns are omitted from the output. If you are wondering how to modify which columns appear in the document listing, note that the macro %thin_list creates a detailed listing like the one in Output 4.16. %restore_list restores the original columns. The code for these macros is included in the Example Code and Data on the author page for this book.

One reason to use the DOCUMENT procedure instead of some external method, such as spreadsheet files, to manage output is that most operating systems do not automatically provide labels of directories or of individual outputs.

Output 4.16: Detailed Listing of the Document with Labels