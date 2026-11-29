
| Function name | Example | Result | Example | Result |
| --- | --- | --- | --- | --- |
| **Numeric** | | | | |
| INT | x=INT(4.32); | x=4 | y=INT(5.789); | y=5 |
| LOG | x=LOG(1); | x=0.0 | y=LOG(10); | y=2.30259 |
| LOG10 | x=LOG10(1); | x=0.0 | y=LOG10(10); | y=1.0 |
| MAX | x=MAX(9.3,8,7.5); | x=9.3 | y=MAX(-3,,5); | y=5 |
| MEAN | x=MEAN(1,4,7,2); | x=3.5 | y=MEAN(2,,3); | y=2.5 |
| MIN | x=MIN(9.3,8,7.5); | x=7.5 | y=MIN(-3,,5); | y=-3 |
| N | x=N(1,,7,2); | x=3 | y=N(,,4,,,); | y=1 |
| NMISS | x=NMISS(1,,7,2); | x=1 | y=NMISS(,,4,,,); | y=3 |
| ROUND | x=ROUND(12.65); | x=13 | y=ROUND(12.65,.1); | y=12.7 |
| SUM | x=SUM(3,5,1); | x=9.0 | y=SUM(4,7,); | y=11 |
| **Date** | | | | |
| DATEJUL | a=60001;<br>x=DATEJUL(a); | x=0 | a=60365;<br>y=DATEJUL(a); | y=364 |
| DAY | a=MDY(4,18,2012);<br>x=DAY(a); | x=18 | a=MDY(9,3,60);<br>y=DAY(a); | y=3 |
| MDY | x=MDY(1,1,1960); | x=0 | m=2; d=1; y=60;<br>Date=MDY(m,d,y); | Date=31 |
| MONTH | a=MDY(4,18,2012);<br>x=MONTH(a); | x=4 | a=MDY(9,3,60);<br>y=MONTH(a); | y=9 |
| QTR | a=MDY(4,18,2012);<br>x=QTR(a); | x=2 | a=MDY(9,3,60);<br>y=QTR(a); | y=3 |
| TODAY | x=TODAY(); | x=today's date | y=TODAY()-1; | y=yesterday's date |
| WEEKDAY | a=MDY(4,13,2012);<br>x=WEEKDAY(a); | x=6 | a=MDY(4,18,2012);<br>y=WEEKDAY(a); | y=4 |
| YEAR | a=MDY(4,13,2012);<br>x=YEAR(a); | x=2012 | a=MDY(1,1,1960);<br>y=YEAR(a); | y=1960 |
| YRDF | a=MDY(4,13,2000);<br>b=MDY(4,13,2012);<br>x=YRDF(a,b,'AGE'); | x=12.0 | a=MDY(4,13,2000);<br>b=MDY(8,13,2012);<br>y=YRDF(a,b,'AGE'); | y=12.3342 |

6 arg is short for argument, which means a literal value, variable name, or expression.

7 A SAS date value is the number of days since January 1, 1960.

## 3.5 Using IF-THEN Statements

Frequently, you want an assignment statement to apply to some observations, but not all—under some conditions, but not others. This is called conditional logic, and you do it with IF-THEN statements:

```
IF condition THEN action;
```

The condition is an expression comparing one thing to another, and the action is what SAS should do when the expression is true, often an assignment statement. For example

```
IF Model = 'Berlinetta' THEN Make = 'Ferrari';
```

This statement tells SAS to set the variable Make equal to Ferrari whenever the variable Model equals Berlinetta. The terms on either side of the comparison may be constants, variables, or expressions. Those terms are separated by a comparison operator, which may be either symbolic or mnemonic. The decision of whether to use symbolic or mnemonic operators depends on your personal preference and the symbols available on your keyboard. Here are the basic comparison operators:

| Symbolic | Mnemonic | Meaning |
| --- | --- | --- |
| = | EQ | equals |
| ~, ^, or - | NE | not equal |
| > | GT | greater than |
| < | LT | less than |
| >= | GE | greater than or equal |
| <= | LE | less than or equal |

The IN operator also makes comparisons, but it works a bit differently. IN compares the value of a variable to a list of values. Here is an example:

```
IF Model IN ('Model T', 'Model A') THEN Make = 'Ford';
```

This statement tells SAS to set the variable Make equal to Ford whenever the value of Model is Model T or Model A.

A single IF-THEN statement can only have one action. If you add the keywords DO and END, then you can execute more than one action. For example

```
IF condition THEN DO;
action;
action;
END;
```

```
IF Model = 'DMC-12' THEN DO;
Make = 'DeLorean';
BodyStyle = 'coupe';
END;
```

The DO statement causes all SAS statements coming after it to be treated as a unit until a matching END statement appears. Together, the DO statement, the END statement, and all the statements in between are called a DO group.

You can also specify multiple conditions with the keywords AND and OR:

```
IF condition AND condition THEN action;
```

For example

```sas
IF Make = 'Alfa Romeo' AND Model = 'Tipo B' THEN Seats = 1;
```

Like the comparison operators, AND and OR may be symbolic or mnemonic:

| Symbolic | Mnemonic | Meaning |
| --- | --- | --- |
| & | AND | all comparisons must be true |
| \|\|, \^, or ! | OR | only one comparison must be true |

Be careful with long strings of comparisons; they can be a logical maze.

**Example** The following data show information about rare antique cars sold at auction. The data values are the make, model, the year the car was made, the number of seats, and the selling price in millions of dollars:

```
DeDion        LaMarquise    1884  4   4.6
Rolls-Royce   Silver Ghost  1912  4   1.7
Mercedes-Benz SSK           1929  2   7.4
Ferrari       F-88          1954  .   3.2
Ferrari       250 Testa Rossa 1957 2  16.3
```

This program reads the data from a file called Auction.dat, and uses IF-THEN statements.

```sas
DATA oldcars;
   INFILE 'c:\\MyRawData\\Auction.dat';
   INPUT Make $ 1-13 Model $ 15-29 YearMade Seats MillionsPaid;
   IF YearMade < 1890 THEN Veteran = 'Yes';
   IF Model = 'F-88' THEN DO;
      Make = 'Oldsmobile';
      Seats = 2;
   END;
RUN;
PROC PRINT DATA = oldcars;
   TITLE 'Cars Sold at Auction';
RUN;
```

This program contains two IF-THEN statements. Cars built before 1890 are classified as Veteran. The first IF-THEN creates a new variable named Veteran and gives it a value of Yes for any car made before 1890. The second IF-THEN uses DO and END to fill in missing data for the model F-88. The output looks like this:

### Cars Sold at Auction

| Obs | Make | Model | YearMade | Seats | MillionsPaid | Veteran |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | DeDion | LaMarquise | 1884 | 4 | 4.6 | Yes |
| 2 | Rolls-Royce | Silver Ghost | 1912 | 4 | 1.7 |  |
| 3 | Mercedes-Benz | SSK | 1929 | 2 | 7.4 |  |
| 4 | Oldsmobile | F-88 | 1954 | 2 | 3.2 |  |
| 5 | Ferrari | 250 Testa Rossa | 1957 | 2 | 16.3 |  |

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_100_0.png)
![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_100_1.png)

## 3.6 Grouping Observations with IF-THEN/ELSE Statements

One common use of IF-THEN statements is for grouping observations. For example, you might have data for each day but need a report by season, or perhaps you have data for each census tract but want to analyze it by state. There are many possible reasons for grouping data, so sooner or later you’ll probably need to do it.

The simplest and most common way to create a grouping variable is with a series of IF-THEN statements.^[a] By adding the keyword ELSE to your IF statements, you can tell SAS that these statements are related.

IF-THEN/ELSE logic takes this basic form:

```
IF condition THEN action;
ELSE IF condition THEN action;
ELSE IF condition THEN action;
```

Notice that the ELSE statement is simply an IF-THEN statement with an ELSE tacked onto the front. You can have any number of these statements.

IF-THEN/ELSE logic has two advantages when compared to a simple series of IF-THEN statements without any ELSE statements. First, it is more efficient, using less computer time; once an observation satisfies a condition, SAS skips the rest of the series. Second, ELSE logic ensures that your groups are mutually exclusive so you don’t accidentally have an observation fitting into more than one group.

Sometimes the last ELSE statement in a series is a little different, containing just an action, with no IF or THEN. Note the final ELSE statement in this series:

```
IF condition THEN action;
ELSE IF condition THEN action;
ELSE action;
```

An ELSE of this kind becomes a default which is automatically executed for all observations failing to satisfy any of the previous IF statements. You can only have one of these statements, and it must be the last in the IF-THEN/ELSE series.

**Example** Here are data from a survey of home improvements. Each record contains three data values: owner’s name, description of the work done, and cost of the improvements in dollars:

```
Bob      kitchen cabinet face-lift     1253.00
Shirley  bathroom addition            11350.70
Silvia   paint exterior                  .
Al       backyard gazebo              3098.63
Norm     paint interior                 647.77
Kathy    second floor addition        75362.93
```
