```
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
```

While the two PROC steps are only slightly different, the reports they produced differ dramatically. The first report is almost identical to the output you would get from a PROC PRINT except for the absence of the OBS column. The second report, since it contained only numeric variables, was summed.

# Report with Character and Numeric Variables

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

# Report with Only Numeric Variables

| Museums | Camping |
|---|---|
| 33 | 50 |

⁸ The Report window is a non-programming approach to using PROC REPORT. For more information, see the SAS Help and Documentation.
⁹ You can override this default by assigning one of your numeric variables a usage type of DISPLAY in a DEFINE statement. See the next section.