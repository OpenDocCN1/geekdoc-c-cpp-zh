# 4.17 Specifying Multiple Formats for Data Cells in PROC TABULATE Output

Using the FORMAT= option in a PROC TABULATE statement, you can easily specify a format for the data cells; but you can only specify one format, and it must apply to all the data cells. If you want to use more than one format in your table, you can do that by putting the FORMAT= option in your TABLE statement.

To apply a format to an individual variable, cross it with the variable name like this:

```
variable-name*FORMAT=format.d
```

Then you insert this rather convoluted construction in your TABLE statement.

```
TABLE Region, MEAN* (Sales*FORMAT=COMMA8.0 Profit*FORMAT=DOLLAR10.2);
```

This TABLE statement applies the COMMA8.0 format to a variable named Sales, and the DOLLAR10.2 format to Profit.

Example Here again are the boat data containing the name of each boat, its home port, whether it is a sailing or power vessel, the type of boat (schooner, catamaran, or yacht), the price of an excursion, and the boat's length.

Silent Lady | Maalea | sail | sch | 95.00 | 64
---|---|---|---|---|---
America II | Maalea | sail | yac | 72.95 | 65
Aloha Anai | Lahaina | sail | cat | 112.00 | 60
Ocean Spirit | Maalea | power | cat | 62.00 | 65
Anuenue | Maalea | sail | sch | 177.50 | 52
Hana Lei | Maalea | power | cat | 88.99 | 110
Leilani | Maalea | power | yac | 99.99 | 45
Kalakaua | Maalea | power | cat | 69.50 | 70
Reef Runner | Lahaina | power | yac | 59.95 | 50
Blue Dolphin | Maalea | sail | yac | 92.95 | 65

Suppose you want to show the mean price and mean length of boats side-by-side in the same report. Using dollar signs makes sense for price, but not for length. In the program below, the format DOLLAR7.2 is applied to the variable Price, while the format 2.0 is applied to Length. Notice that the FORMAT= options are crossed with the variables using an asterisk.

```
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