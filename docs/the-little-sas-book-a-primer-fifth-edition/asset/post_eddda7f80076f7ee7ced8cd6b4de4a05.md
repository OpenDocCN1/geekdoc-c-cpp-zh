
## 6.4 Combining Data Sets Using a One-to-One Match Merge

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_200_0.png)

When you want to match observations from one data set with observations from another, use the MERGE statement in the DATA step. If you know the two data sets are in EXACTLY the same order, you don’t have to have any common variables between the data sets. Typically, however, you will want to have, for matching purposes, a common variable or several variables which taken together uniquely identify each observation. This is important. Having a common variable to merge by ensures that the observations are properly matched. For example, to merge patient data with billing data, you would use the patient ID as a matching variable. Otherwise you risk getting Mary Smith’s visit to the obstetrician mixed up with Matthew Smith’s visit to the optometrist.

Merging SAS data sets is a simple process. First, if the data are not already sorted, use the SORT procedure to sort all data sets by the common variables. Then, in the DATA statement, name the new SAS data set to hold the results and follow with a MERGE statement listing the data sets to be combined.⁴ Use a BY statement to indicate the common variables:

```
DATA new-data-set;
   MERGE data-set-1 data-set-n;
   BY variable-list;
```

If you merge two data sets, and they have variables with the same names—besides the BY variables—then variables from the second data set will overwrite any variables having the same name in the first data set.

**Example** A Belgian chocolatier keeps track of the number of each type of chocolate sold each day. The code number for each chocolate and the number of pieces sold that day are kept in a file. In a separate file she keeps the names and descriptions of each chocolate as well as the code number. In order to print the day’s sales along with the descriptions of the chocolates, the two files must be merged together using the code number as the common variable. Here is a sample of the data:

```
Sales data
C865 15
K086  9
A536 21
5163 34
K014  1
A206 12
B713 29
```

```
Description
A536 Walnoot       Walnut halves in bed of dark chocolate
B713 Frambozen      Raspberry marzipan covered in milk chocolate
C865 Vanille        Vanilla-flavored rolled in ground hazelnuts
K014 Kroon          Milk chocolate with a mint cream center
K086 Koning         Hazelnut paste in dark chocolate
M515 Pyramide      White with dark chocolate trimming
5163 Orbeais      Chocolate cream in dark chocolate
```

The first two parts of the following program read the descriptions and sales data. The descriptions data are already sorted by CodeNum, so we don’t need to use PROC SORT. The sales data are not sorted, so a PROC SORT follows the DATA step. (If you attempt to merge data which are not sorted, SAS will refuse and give you this error message: ERROR: BY variables are not properly sorted.)

```
DATA descriptions;
INFILE 'c:\MyRawData\chocolate.dat' TRUNCOVER;
INPUT CodeNum $ 1-4 Name $ 6-14 Description $ 15-60;
RUN;
DATA sales;
INFILE 'c:\MyRawData\chocsales.dat';
INPUT CodeNum $ 1-4 PiecesSold 6-7;
PROC SORT DATA = sales;
BY CodeNum;
RUN;
* Merge data sets by CodeNum;
DATA chocolates;
MERGE sales descriptions;
BY CodeNum;
RUN;
PROC PRINT DATA = chocolates;
TITLE "Today's Chocolate Sales";
RUN;
```

The final part of the program creates a data set named CHOCOLATES by merging the SALES data set and the DESCRIPTIONS data set. The common variable CodeNum in the BY statement is used for matching purposes. The following output shows the final data set after merging:

### Today’s Chocolate Sales

| Obs | CodeNum | PiecesSold | Name | Description |
|---|---|---|---|---|
| 1 | A206 | 12 | Mokka | Coffee buttercream in dark chocolate |
| 2 | A536 | 21 | Walnoot | Walnut halves in bed of dark chocolate |
| 3 | B713 | 29 | Frambozen | Raspberry marzipan covered in milk chocolate |
| 4 | C865 | 15 | Vanille | Vanilla-flavored rolled in ground hazelnuts |
| 5 | K014 | 1 | Kroon | Milk chocolate with a mint cream center |
| 6 | K086 | 9 | Koning | Hazelnut paste in dark chocolate |
| 7 | M515 | . | Pyramide | White with dark chocolate trimming |
| 8 | 5163 | 34 | Orbeais | Chocolate cream in dark chocolate |

Notice that the final data set has a missing value for PiecesSold in the seventh observation. This is because there were no sales for the Pyramide chocolate. All observations from both data sets were included in the final data set whether they had a match or not.

⁴ Starting with SAS 9.2, you can use numbered range lists and prefix name lists for data set lists in MERGE statements. This is similar to the variable name lists covered in section 3.12. See the SAS Help and Documentation for details.

## 6.5 Combining Data Sets Using a One-to-Many Match Merge

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_202_0.png)

Sometimes you need to combine two data sets by matching one observation from one data set with more than one observation in another. Suppose you had data for every state in the U.S. and wanted to combine it with data for every county. This would be a one-to-many match merge because each state observation matches with many county observations.

The statements for a one-to-many match merge are identical to the statements for a one-to-one match merge:

```
DATA new-data-set;
   MERGE data-set-1 data-set-2;
   BY variable-list;
```

The order of the data sets in the MERGE statement does not affect the matching. In other words, a one-to-many merge will match the same observations as a many-to-one merge.

Before you merge two data sets, they must be sorted by one or more common variables. If your data sets are not already sorted in the proper order, then use PROC SORT to do the job.

You cannot do a one-to-many merge without a BY statement. SAS uses the variables listed in the BY statement to decide which observations belong together. Without a BY statement, SAS simply joins together the first observation from each data set, then the second observation from each data set, and so on. In other words, SAS performs a one-to-one unmatched merge, which is probably not what you want.

If you merge two data sets, and they contain variables with the same name—besides the BY variables—then you should either rename the variables or drop one of the duplicate variables. Otherwise variables from the second data set may overwrite variables having the same name in the first data set. For example, if you merge two data sets that each contain a variable named BirthDate, then you could rename the variables (perhaps as BirthDate1 and BirthDate2), or you could simply drop BirthDate from one data set. Then the values of BirthDate will not overwrite each other. You can use the RENAME= and DROP= data set options (discussed in section 6.11) to prevent the overwriting of data values.

**Example** A distributor of athletic shoes is putting all its shoes on sale at 20 to 30% off the regular price. The distributor has two data files, one with information about each type of shoe and one with the discount factors. The first file contains one record for each shoe with values for style, type of exercise (running, walking, or cross-training), and regular price. The second file contains one record for each type of exercise and its discount. Here are the two raw data files:

- **Shoes data**
  - Max Flight running 142.99
  - Zip Fit Leather walking 83.99
  - Zoom Airborne running 112.99
  - Light Step walking 73.99
  - Max Step Woven walking 75.99
  - Zip Sneak c-train 92.99

- **Discount data**
  - c-train .25
  - running .30
  - walking .20

To find the sale price, the following program combines the two files:

```
DATA regular;
   INFILE 'c:\MyRawData\Shoe.dat';
   INPUT Style $ 1-15 ExerciseType $ RegularPrice;
RUN;
PROC SORT DATA = regular;
   BY ExerciseType;
RUN;
DATA discount;
   INFILE 'c:\MyRawData\Disc.dat';
   INPUT ExerciseType $ Adjustment;
RUN;
* Perform many-to-one type merge;
DATA prices;
   MERGE regular discount;
   BY ExerciseType;
   NewPrice = ROUND(RegularPrice - (RegularPrice * Adjustment), .01);
RUN;
PROC PRINT DATA = prices;
   TITLE 'Price List for May';
RUN;
```

The first DATA step reads the regular prices, creating a data set named REGULAR. That data set is then sorted by ExerciseType using PROC SORT. The second DATA step reads the price adjustments, creating a data set named DISCOUNT. This data set is already arranged by ExerciseType, so it doesn't have to be sorted. The third DATA step creates a data set named PRICES, merging the first two data sets by ExerciseType, and computes a variable called NewPrice. The output looks like this:

### Price List for May

| Obs | Style | ExerciseType | RegularPrice | Adjustment | NewPrice |
|---|---|---|---|---|---|
| 1 | Zip Sneak | c-train | 92.99 | 0.25 | 69.74 |
| 2 | Max Flight | running | 142.99 | 0.30 | 100.09 |
| 3 | Zoom Airborne | running | 112.99 | 0.30 | 79.09 |
| 4 | Zip Fit Leather | walking | 83.99 | 0.20 | 67.19 |
| 5 | Light Step | walking | 73.99 | 0.20 | 59.19 |
| 6 | Max Step Woven | walking | 75.99 | 0.20 | 60.79 |

Notice that the values for Adjustment from the DISCOUNT data set are repeated for every observation in the REGULAR data set with the same value of ExerciseType.
