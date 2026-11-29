# 4.24 Grouping Data in Procedures with User-Defined Formats

With user-defined formats you can group data in procedure output without creating a new variable. This is handy for cases where you have a lot of data, and it takes a long time to run a DATA step. Also, using this method it is easy to change the groupings by simply creating a new format. This method works for procedures that group data such as PROC FREQ, PROC TABULATE, PROC MEANS with a CLASS statement, and PROC REPORT with GROUP or ACROSS variables.

Grouping data this way is a two-step process. First, use the FORMAT procedure to define a format that assigns all the values that you want to group together to a text string. Second, use the FORMAT statement in the procedure to assign the format to the variable to be grouped.

**Example** The staff of the local library want to see the type of books people check out by age group. They have the age of the patron in years and the book type: fiction, mystery, science fiction, biography, non-fiction, and reference. Here are data with nine observations per line:
17 sci 9 bio 28 fic 50 mys 13 fic 32 fic 67 fic 81 non 38 non
53 non 16 sci 15 bio 61 fic 52 ref 22 mys 76 bio 37 fic 86 fic
49 mys 78 non 45 sci 64 bio 8 fic 11 non 41 fic 46 ref 69 fic
34 fic 26 mys 23 sci 74 ref 15 sci 27 fic 23 mys 63 fic 78 non
40 bio 12 fic 29 fic 54 sci 67 fic 60 fic 38 sci 42 fic 80 fic

Here is the program that reads the data and creates two user-defined formats, one to group the age data, and one for the book type. The FREQ procedures count the number of books by age group and book type. The Age variable is grouped into four categories using the AGEBPA, user-defined format in the first PROC FREQ while the second PROC FREQ groups age into two categories using the AGEGPB. format. In both PROC FREQs, BookType is grouped into two categories using the $TYP. user-defined format.

```
DATA books;
  INFILE 'c:\MyRawData\LibraryBooks.dat';
  INPUT Age BookType $ @0;
RUN;
*Define formats to group the data;
PROC FORMAT;
  VALUE agegpa
    0-18   = '0 to 18'
    19-25  = '19 to 25'
    26-50  = '26 to 49'
    50-HIGH = '50 +';
  VALUE agegpb
    0-25   = '0 to 25'
    26-HIGH = '26 +';
  VALUE $typ
    'bio','non','ref' = 'Non-Fiction'
    'fic','mys','sci' = 'Fiction';
RUN;
```