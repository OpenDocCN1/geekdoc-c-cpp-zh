```
    Dinosaur              NM  West  2   6
    Ellis Island          NM  East  1   0
    Everglades            NP  East  5   2
    Grand Canyon          NP  West  5   3
    Great Smoky Mountains NP  East  3  10
    Hawaii Volcanoes      NP  West  2   2
    Lava Beds             NM  West  1   1
    Statue of Liberty     NM  East  1   0
    Theodore Roosevelt    NP  .     2   2
    Yellowstone           NP  West  9  11
    Yosemite              NP  West  2  13
```

The following PROC REPORT contains two DEFINE statements. The first defines Region with a usage type of ORDER. The second specifies a column header for the variable Camping. Camping is a numeric variable and has a default usage of ANALYSIS, so the DEFINE statement does not change its usage. The MISSING option in the PROC REPORT statement tells SAS to include observations with missing values of Region.

```
    DATA natparks;
       INFILE 'c:\\MyRawData\\Parks.dat';
       INPUT Name $ 1-21 Type $ Region $ Museums Camping;
    RUN;
    * PROC REPORT with ORDER variable, MISSING option, and column header;
    PROC REPORT DATA = natparks NOWINDOWS MISSING;
       COLUMN Region Name Museums Camping;
       DEFINE Region / ORDER;
       DEFINE Camping / ANALYSIS 'Campgrounds';
       TITLE 'National Parks and Monuments Arranged by Region';
    RUN;
```

Here are the results:

# **National Parks and Monuments Arranged by Region**

| Region | Name | Museums | Campgrounds |
|---|---|---|---|
| | Theodore Roosevelt | 2 | 2 |
| East | Ellis Island | 1 | 0 |
| | Everglades | 5 | 2 |
| | Great Smoky Mountains | 3 | 10 |
| | Statue of Liberty | 1 | 0 |
| West | Dinosaur | 2 | 6 |
| | Grand Canyon | 5 | 3 |
| | Hawaii Volcanoes | 2 | 2 |
| | Lava Beds | 1 | 1 |
| | Yellowstone | 9 | 11 |
| | Yosemite | 2 | 13 |