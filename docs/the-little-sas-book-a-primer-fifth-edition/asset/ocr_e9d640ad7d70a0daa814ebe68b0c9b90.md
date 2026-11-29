| | | | | | |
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
| Blue Dolphin | Maalea | sail | cat | 92.95 | 65 |

Suppose you want a report showing the number of boats of each type that are sailing or power vessels for each port. The following DATA step reads the data from a raw data file named Boats.dat. Then PROC TABULATE creates a three-dimensional report with the values of Port for the pages, Locomotion for the rows, and Type for the columns.

```
```sas
DATA boats;
   INFILE 'c:\MyRawData\Boats.dat';
   INPUT Name $ 1-12 Port $ 14-20 Locomotion $ 22-26 Type $ 28-30
         Price 32-37 Length 39-41;
RUN;
* Tabulations with three dimensions;
PROC TABULATE DATA = boats;
   CLASS Port Locomotion Type;
   TABLE Port, Locomotion, Type;
   TITLE 'Number of Boats by Port, Locomotion, and Type';
RUN;
```
```

This report has two pages, one for each value of the page dimension. Here is the first page:

# Number of Boats by Port, Locomotion, and Type

**Port Maalea**

| | Type | | |
|---|---|---|---|
| | cat | sch | yac |
| Locomotion | N | N | N |
| power | 3 | | 1 |
| sail | 1 | 2 | 1 |

The value of the page dimension appears in the top, left corner of the table. You can see that this is the page for the port of Maalea. The heading N tells you that the numbers in this table are simple counts, the number of boats in each group.