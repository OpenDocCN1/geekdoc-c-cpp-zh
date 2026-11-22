
```
PROC DOCUMENT NAME=myodoc;
LIST;
RUN;
```

Here is the listing.

Listing of: \Work.Mydoc\
Order by: Insertion
Number of levels: 1

| Obs | Path | Type |
| --- | --- | --- |
| 1 | einstein#1 | Batch |

We can also replay it to a destination.

```
ODS HTML;
PROC DOCUMENT NAME=myodoc;
REPLAY;
RUN;
ODS HTML CLOSE;
```

Figure 8.9 shows what the output looks like.

## Figure 8.9: Replaying plain text output from an ODS Document

![](img/04d1444625f83101f990f6a952c7f087_172_0.png)

## Operating on a Document Using CALL EXECUTE

This tip is just as much a tip about the CALL EXECUTE function as it is a tip about a document, but it demonstrates a way to work on documents in a more automated fashion. In this tip, we will capture the contents of PROC DOCUMENT's LIST statement and loop over it with a DATA step. In the DATA step, we can use CALL EXECUTE to operate on each of the paths in the document. It's easier than it sounds but does take a few steps, so let's look at some code.

The code below does the steps described above. The macro that is called for each path in the document strips all titles, footnotes, notes, and page breaks from the output objects.

```
/* create a document */
ODS HTML FILE='before.html';
ODS DOCUMENT NAME=mydoc(WRITE);
PROC CONTENTS DATA=sashelp.class;
RUN;
PROC MEANS DATA=sashelp.class;
VAR height weight;
RUN;
ODS DOCUMENT CLOSE;
ODS HTML CLOSE;
```

```
/* list the contents of the document to a data set */
PROC DOCUMENT NAME=mydoc;
ODS OUTPUT properties=doclist;
LIST / LEVELS=ALL;
RUN;
```

```
/* strip all notes, titles, and page breaks */
/*%macro strip_obj( docname, path );*/
PROC DOCUMENT NAME=&docname;
OBBNOTE &path;
OBANOTE &path;
OBTITLE &path;
OBSTITLE &path;
OBFOOTN &path;
OBPAGE &path / DELETE;
OBPAGE &path / AFTER DELETE;
RUN;
```

%mend strip_titles;

/* loop over data and call macro on each path */
DATA _NULL_;
SET doclist;
IF type ~= 'Dir' THEN
CALL EXECUTE("%strip_obj( mydoc, ' || path || ')");
RUN;
```

```
/* replay the document */
ODS HTML FILE='after.html';
PROC DOCUMENT NAME=mydoc;
REPLAY;

RUN;
ODS HTML CLOSE;
```

Figure 8.10 shows the output before processing the document with CALL EXECUTE.

## Figure 8.10: The report before stripping titles, notes, and page breaks

### The SAS System
### The CONTENTS Procedure

| Data Set Name | SASHELP.CLASS | Observations | 19 |
|---|---|---|---|
| Member Type | DATA | Variables | 5 |
| Engine | V9 | Indexes | 0 |
| Created | 06/19/2013 19:29:13 | Observation Length | 40 |
| Last Modified | 06/19/2013 19:29:13 | Deleted Observations | 0 |
| Protection | | Compressed | NO |
| Data Set Type | | Sorted | NO |
| Label | Student Data | | |
| Data Representation | WINDOWS_32 | | |
| Encoding | utf-8 ASCII (ANSI) | | |

### Engine/Host Dependent Information

| Data Set Page Size | 65536 |
|---|---|
| Number of Data Set Pages | 1 |
| First Data Page | 1 |
| Max Obs per Page | 1632 |
| Obs in First Data Page | 19 |
| Number of Data Set Repairs | 0 |
| ExtendObsCounter | YES |
| Filename | C:\SAS\sasuser\v94\...\sashelp\class.sas7bdat |
| Release Created | 9.0401M0 |
| Host Created | NET_SRV |

### Alphabetic List of Variables and Attributes

| # | Variable | Type | Len |
|---|---|---|---|
| 3 | Age | Num | 8 |
| 4 | Height | Num | 8 |
| 1 | Name | Char | 8 |
| 2 | Sex | Char | 1 |
| 6 | Weight | Num | 8 |

### The SAS System
### The MEANS Procedure

| Variable | N | Mean | Std Dev | Minimum | Maximum |
|---|---|---|---|---|---|
| Height | 19 | 62.3368421 | 5.1270752 | 51.0000000 | 72.0000000 |
| Weight | 19 | 100.2631579 | 22.7736336 | 50.0000000 | 150.0000000 |

Figure 8.11 shows the output afterward. Notice that all titles and page breaks are gone.

## Figure 8.11: The report after stripping the titles, notes, and page breaks using CALL EXECUTE

| Data Set Name | SASHELP.CLASS | Observations | 19 |
|---|---|---|---|
| Member Type | DATA | Variables | 5 |
| Engine | V9 | Indexes | 0 |
| Created | 06/19/2013 19:29:13 | Observation Length | 40 |
| Last Modified | 06/19/2013 19:29:13 | Deleted Observations | 0 |
| Protection | | Compressed | NO |
| Data Set Type | | Sorted | NO |
| Label | Student Data | | |
| Data Representation | WINDOWS_32 | | |
| Encoding | wlatin1 ASCII (ANSI) | | |

### Engine/Host Dependent Information

| Engine/Host Dependent Information | |
|---|---|
| Data Set Page Size | 65536 |
| Number of Data Set Pages | 1 |
| First Data Page | 1 |
| Max Obs per Page | 1632 |
| Obs in First Data Page | 19 |
| Number of Data Set Repairs | 0 |
| ExtendObsCounter | YES |
| Filename | C:\SAS\...\sashelp\class.sas7bdat |
| Release Created | 9.0401M0 |
| Host Created | X64_SRV |

### Alphabetic List of Variables and Attributes

| Alphabetic List of Variables and Attributes | | | |
|---|---|---|---|
| # | Variable | Type | Len |
| 3 | Age | Num | 8 |
| 4 | Height | Num | 8 |
| 1 | Name | Char | 8 |
| 2 | Sex | Char | 1 |
| 5 | Weight | Num | 8 |

| Variable | N | Mean | Std Dev | Minimum | Maximum |
|---|---|---|---|---|---|
| Height | 19 | 62.3368421 | 5.1270752 | 51.3000000 | 72.0000000 |
| Weight | 19 | 100.0263158 | 22.7733936 | 50.5000000 | 150.0000000 |

## Index

### Symbols

^ symbol 27–28

### A

- accessing data in document output objects directly 137–138
- actions, recording in Documents window 128
- ad hoc tables, with report writing interface 38–40
- adding
  - background images 103–105
  - JavaScript effects to ODS HTML 84–85
  - metadata to PDF documents 106–107
  - watermark effects 103–105
- aggregate reports, creating 130–131
- ANCHOR= option 67
- attributes 92–93
  - See also specific attributes
- AUTHOR= option 107

### B

- background effects
  - using background images on tables 58–59
  - using gradients backgrounds 88–89
- background images
  - adding 103–105
  - using on tables 58–59
- BACKGROUNDIMAGE attribute 88
- BITMAP_MODE sub-option, OPTIONS statement 92
- bitmaps
  - creating of tables 105–106
  - inlining 92
- blank lines, controlling in PRINT procedure 31–33
- blocks of text, generating 40–42
- BODY= option 80
- BORDERCOLLAPSE attribute 54
- borders and padding
  - about 52
  - BORDERCOLLAPSE attribute 54
  - BORDERSPACING attribute 54
  - CELLPADDING attribute 52–53
  - PADDING attribute 52–53
- BORDERSPACING attribute 54
- bulleted lists, generating 40–44

### C

- CALL EXECUTE, operating on documents using 140–142
- cascading style sheets (CSS)
  - alternating row colors in 56–57
  - color models 64–65
  - creating styles 49–50
  - displaying Document Object Model 65–66
  - generating external CSS files 75–76
  - BY group styling in 69–71
  - importing from CSS 62
  - referencing CSS styles 62
  - selecting styles based on media types in 63–64
  - setting global font for printer destinations in 66–67
  - specifying multiple CSS files 78
  - specifying your own CSS files 76–78
  - using 61
  - using IDs in 67–68
  - using styles in 100–102
- cell merging, preventing in TABULATE procedure 34–35, 123
- CELLPADDING attribute 52–53
- CELLSTYLE_AS statement 37, 55–56
- changing
  - image format used by graphs 85–86
  - page orientation 96–97
- closing all ODS destinations 6
- CMYK(...) 64
- CMYKA(...) 64
- color models, CSS 64
- COLUMN statement 36
- COLUMNS= option 95–96
- COLUMN_SPAN 39
- comparing Excel formats 111–112
- CONTENTS procedure 7, 9, 12, 38
- controlling
  - blank lines in PRINT procedure 31–32
  - borders individually 54–55
  - ODS (Output Delivery System) 3–27
  - page breaks 96, 98–100
  - worksheet names manually 119–120
- COUNT= option 32
- creating
  - aggregate reports 130–131
  - bitmaps of tables 105–106
  - blocks of text 40–44
  - bulleted lists 40–43
  - CSS styles 49–50
  - custom table of contents 125-130
  - document fragments 80
  - external CSS files 75–76
  - nested lists 41–42
  - one-shot tables 29–31
  - output data sets 17–18
  - output using Internet services 21–24
  - samples of styles 46–50
  - secured PDF documents 108
  - spanned rows in REPORT procedure 33–34
  - styles 46–50
  - tables with DATA_NULL_ 35–37
- CSS (cascading style sheets)
  - alternating row colors in 65
  - color models 64–65
  - creating styles 46–48
  - displaying Document Object Model 65–66
  - generating external CSS files 75–76
  - BY group styling in 69–71
  - importing from CSS 61
  - referencing CSS styles 62
  - selecting styles based on media types in 63–64
  - setting global font for printer destinations in 66–67
  - specifying multiple CSS files 78
  - specifying your own CSS files 76–77
  - using 61–71
  - using IDs in 67–69
  - using styles in 100–102
- CSSSTYLE= option 62, 64, 70, 100-102
- custom fonts, installing 103
- customizing report structure 125–131

### D

- data, accessing in document output objects directly 137–138
- DATA argument 39
- DATA= option 41
- DATA step 16, 35-36, 140-142
- DATA_NULL_, creating tables with 35–37
- DEBUG option 23
- DELIMITER option 27
- destinations
  - closing all 4–6
  - interleaving 7–8
  - querying open 16–17
  - running multiple instances of one 8–11
