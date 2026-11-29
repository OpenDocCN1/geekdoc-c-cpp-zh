
## The following program

The following program is the same as the one in the previous section except that the headers have been changed. To start with, a FORMAT procedure creates a user-defined format named $typ$.

```sas
DATA boats;
INFILE "c:\\MyRawData\\Boats.dat";
INPUT Name $ 1-12 Port $ 14-20 Locomotion $ 22-26 Type $ 28-30 Price 32-37 Length 39-41;
RUN;
* Changing headers;
PROC FORMAT;
    VALUE $typ
        'cat' = 'catamaran'
        'sch' = 'schooner'
        'yac' = 'yacht';
    PROC TABULATE DATA = boats FORMAT=DOLLAR9.2;
    CLASS Locomotion Type;
    VAR Price;
    FORMAT Type $typ.;
    TABLE Locomotion=' ALL,
        MEAN=/*Price='Mean Price by Type of Boat'*/ (Type=' ALL)
        /BOX='Full Day Excursions' MISSTEXT='none';
    TITLE;
    RUN;
```

This program does not require the ROW=FLOAT option because the only variable being set to blank in the row dimension is a class variable. If you put an analysis variable or statistics keyword in the row dimension and set it equal to blank, then you would need to add the ROW=FLOAT option to remove empty boxes. Here is the output:

| | | catamaran | schooner | yacht | All |
|---|---|---|---|---|---|
| Full Day Excursions | Mean Price by Type of Boat | | | | |
| power | $73.50 | none | $79.97 | $76.09 | |
| sail | $102.48 | $136.25 | $72.95 | $110.08 | |
| All | $85.09 | $136.25 | $77.63 | $93.08 | |

This output is the same as the output in the preceding section, except for the new headers. Notice how much cleaner and more compact this report is.

> You can also change variable headers with a LABEL statement (section 4.1), and keyword headers with a KEYLABEL statement. However, the TABLE-statement method used in this section is the only way that you can remove a variable header without leaving a blank box behind.

## 4.17 Specifying Multiple Formats for Data Cells in PROC TABULATE Output

Using the FORMAT= option in a PROC TABULATE statement, you can easily specify a format for the data cells; but you can only specify one format, and it must apply to all the data cells. If you want to use more than one format in your table, you can do that by putting the FORMAT= option in your TABLE statement.

To apply a format to an individual variable, cross it with the variable name like this:

```text
variable-name*FORMAT=format.d
```

Then you insert this rather convoluted construction in your TABLE statement.

```text
TABLE Region, MEAN* (Sales*FORMAT=COMMA8.0 Profit*FORMAT=DOLLAR10.2);
```

This TABLE statement applies the COMMA8.0 format to a variable named Sales, and the DOLLAR10.2 format to Profit.

**Example** Here again are the boat data containing the name of each boat, its home port, whether it is a sailing or power vessel, the type of boat (schooner, catamaran, or yacht), the price of an excursion, and the boat's length.

| | Maalea | sail | sch | 95.00 | 64 |
|---|---|---|---|---|---|
| Silent Lady | Maalea | sail | sch | 95.00 | 64 |
| America II | Maalea | sail | yac | 72.95 | 65 |
| Aloha Anai | Lahaina | sail | cat | 112.00 | 60 |
| Ocean Spirit | Maalea | power | cat | 62.00 | 65 |
| Anuenue | Maalea | sail | sch | 177.50 | 52 |
| Hana Lei | Maalea | power | cat | 88.99 | 110 |
| Leilani | Maalea | power | yac | 99.99 | 45 |
| Kalakaua | Maalea | power | cat | 69.50 | 70 |
| Reef Runner | Lahaina | power | yac | 59.95 | 50 |
| Blue Dolphin | Maalea | sail | yac | 92.95 | 65 |

Suppose you want to show the mean price and mean length of boats side-by-side in the same report. Using dollar signs makes sense for price, but not for length. In the program below, the format DOLLAR7.2 is applied to the variable Price, while the format 2.0 is applied to Length. Notice that the FORMAT= options are crossed with the variables using an asterisk.

```sas
DATA boats;
INFILE 'c:\MyRawData\Boats.dat';
INPUT Name $ 1-12 Port $ 14-20 Locomotion $ 22-26 Type $ 28-30
Price 32-37 Length 39-41;
RUN;
* Using the FORMAT= option in the TABLE statement;
PROC TABULATE DATA = boats;
CLASS Locomotion Type;
VAR Price Length;
TABLE Locomotion ALL,
MEAN * (Price*FORMAT=DOLLAR7.2 Length*FORMAT=2.0) * (Type ALL);
TITLE 'Price and Length by Type of Boat';
RUN;
```

Here is the resulting output:

### Price and Length by Type of Boat

| Locomotion | Mean Price | | | | Mean Length | | | |
|---|---|---|---|---|---|---|---|---|
| | cat | sch | yac | All | cat | sch | yac | All |
| power | $73.50 | | $79.97 | $76.09 | 82 | . | 48 | 68 |
| sail | $102.48 | $136.25 | $72.95 | $110.08 | 63 | 58 | 65 | 61 |
| All | $85.09 | $136.25 | $77.63 | $93.08 | 74 | 58 | 53 | 65 |

Notice that the values for Price are printed with dollar signs and decimal places, while the values for Length are printed without these.

## 4.18 Producing Simple Output with PROC REPORT

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_150_0.png)

The REPORT procedure shares features with the PRINT, MEANS, TABULATE, and SORT procedures and the DATA step. With all those features rolled into one procedure, it’s not surprising that PROC REPORT can be complex—in fact entire books have been written about it—but with all those features comes power.

Here is the general form of a basic REPORT procedure:

```sas
PROC REPORT NOWINDOWS;
   COLUMN variable-list;
```

In its simplest form, the COLUMN statement is similar to a VAR statement in PROC PRINT, telling SAS which variables to include and in what order. If you leave out the COLUMN statement, SAS will, by default, include all the variables in your data set. If you leave out the NOWINDOWS option, SAS will open the interactive Report window.³

**Numeric versus character data** The type of report you get from PROC REPORT depends, in part, on the type of data you use. If you have at least one character variable in your report, then, by default, you will get a detail report with one row per observation. If, on the other hand, your report includes only numeric variables, then, by default, PROC REPORT will sum those variables. Even dates will be summed, by default, because they are numeric.⁴

**Example** Here are data about national parks and monuments in the USA. The variables are name, type (NP for national park or NM for national monument), region (East or West), number of museums (including visitor centers), and number of campgrounds.

| | | | | |
|---|---|---|---|---|
| Dinosaur | NM | West | 2 | 6 |
| Ellis Island | NM | East | 1 | 0 |
| Everglades | NP | East | 5 | 2 |
| Grand Canyon | NP | West | 5 | 3 |
| Great Smoky Mountains | NP | East | 3 | 10 |
| Hawaii Volcanoes | NP | West | 2 | 2 |
| Lava Beds | NM | West | 1 | 1 |
| Statue of Liberty | NM | East | 1 | 0 |
| Theodore Roosevelt | NP | . | 2 | 2 |
| Yellowstone | NP | West | 2 | 11 |
| Yosemite | NP | West | 2 | 13 |

The following program reads the data in a DATA step, and then runs two reports. The first report has no COLUMN statement so SAS will use all the variables, while the second uses a COLUMN statement to select just the numeric variables.

```sas
DATA natparks;
  INFILE 'c:\\MyRawData\\Parks.dat';
  INPUT Name $ 1-21 Type $ Region $ Museums Camping;
RUN;
PROC REPORT DATA = natparks NOWINDOWS;
  TITLE 'Report with Character and Numeric Variables';
RUN;
PROC REPORT DATA = natparks NOWINDOWS;
  COLUMN Museums Camping;
  TITLE 'Report with Only Numeric Variables';
RUN;
```

While the two PROC steps are only slightly different, the reports they produced differ dramatically. The first report is almost identical to the output you would get from a PROC PRINT except for the absence of the OBS column. The second report, since it contained only numeric variables, was summed.

### Report with Character and Numeric Variables

| Name | Type | Region | Museums | Camping |
|---|---|---|---|---|
| Dinosaur | NM | West | 2 | 6 |
| Ellis Island | NM | East | 1 | 0 |
| Everglades | NP | East | 5 | 2 |
| Grand Canyon | NP | West | 5 | 3 |
| Great Smoky Mountains | NP | East | 3 | 10 |
| Hawaii Volcanoes | NP | West | 2 | 2 |
| Lava Beds | NM | West | 1 | 1 |
| Statue of Liberty | NM | East | 1 | 0 |
| Theodore Roosevelt | NP | West | 2 | 2 |
| Yellowstone | NP | West | 9 | 11 |
| Yosemite | NP | West | 2 | 13 |

### Report with Only Numeric Variables

| Museums | Camping |
|---|---|
| 33 | 50 |

⁸ The Report window is a non-programming approach to using PROC REPORT. For more information, see the SAS Help and Documentation.
⁹ You can override this default by assigning one of your numeric variables a usage type of DISPLAY in a DEFINE statement. See the next section.
