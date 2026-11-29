
The team wants two additional variables in their data set. One shows the cumulative number of runs for the season, and the other shows the maximum number of runs in a game to date. The following program uses a sum statement to compute the cumulative number of runs, and the RETAIN statement and MAX function to determine the maximum number of runs in a game to date:

```sas
* Using RETAIN and sum statements to find most runs and total runs;
DATA gamestats;
   INFILE 'c:\MyRawData\Games.dat';
   INPUT Month 1 Day 3-4 Team $ 6-25 Hits 27-28 Runs 30-31;
   RETAIN MaxRuns;
   MaxRuns = MAX(MaxRuns, Runs);
   RunsToDate + Runs;
RUN;
PROC PRINT DATA = gamestats;
   TITLE "Season's Record to Date";
RUN;
```

The variable MaxRuns is set equal to the maximum of its value from the previous iteration of the DATA step (since it appears in the RETAIN statement) or the value of the variable Runs. The variable RunsToDate adds the number of runs per game, Runs, to itself while retaining its value from one iteration of the DATA step to the next. This produces a cumulative record of the number of runs.

Here are the results:

# Season's Record to Date

| Obs | Month | Day | Team | Hits | Runs | MaxRuns | RunsToDate |
|---:|---:|---:|---|---:|---:|---:|---:|
| 1 | 6 | 19 | Columbia Peaches | 8 | 3 | 3 | 3 |
| 2 | 6 | 20 | Columbia Peaches | 10 | 5 | 5 | 8 |
| 3 | 6 | 23 | Plains Peanuts | 3 | 4 | 5 | 12 |
| 4 | 6 | 24 | Plains Peanuts | 7 | 2 | 5 | 14 |
| 5 | 6 | 25 | Plains Peanuts | 12 | 8 | 8 | 22 |
| 6 | 6 | 30 | Gilroy Garlics | 4 | 4 | 8 | 26 |
| 7 | 7 | 1 | Gilroy Garlics | 9 | 4 | 8 | 30 |
| 8 | 7 | 4 | Sacramento Tomatoes | 15 | 9 | 9 | 39 |
| 9 | 7 | 4 | Sacramento Tomatoes | 10 | 10 | 10 | 49 |
| 10 | 7 | 5 | Sacramento Tomatoes | 2 | 3 | 10 | 52 |

# 3.11 Simplifying Programs with Arrays

Sometimes you want to do the same thing to many variables. You may want to take the log of every numeric variable or change every occurrence of zero to a missing value. You could write a series of assignment statements or IF statements, but if you have a lot of variables to transform, using arrays will simplify and shorten your program.

An array is an ordered group of similar items. You might think your local mall has a nice array of stores to choose from. In SAS, an array is a group of variables. You can define an array to be any group of variables you like, as long as they are either all numeric or all character. The variables can be ones that already exist in your data set, or they can be new variables that you want to create.

Arrays are defined using the ARRAY statement in the DATA step. The ARRAY statement has the following general form:

```
ARRAY name (n) $ variable-list;
```

In this statement, *name* is a name you give to the array, and *n* is the number of variables in the array. Following the (n) is a list of variable names. The number of variables in the list must equal the number given in parentheses. (You may use [ ] or { } instead of parentheses if you like.) This is called an explicit array, where you explicitly state the number of variables in the array. The $ is needed if the variables are character, and is only necessary if the variables have not previously been defined.

The array itself is not stored with the data set; it is defined only for the duration of the DATA step. You can give the array any name, as long as it does not match any of the variable names in your data set or any SAS keywords. The rules for naming arrays are the same as those for naming variables (must be 32 characters or fewer and start with a letter or underscore followed by letters, numerals, or underscores).

To reference a variable using the array name, give the array name and the subscript for that variable. The first variable in the variable list has subscript 1, the second has subscript 2, and so forth. So if you have an array defined as

```
ARRAY store (4) Macys Penneys Sears Target;
```

STORE(1) is the variable Macys, STORE(2) is the variable Penneys, STORE(3) is the variable Sears, and STORE(4) is the variable Target. This is all just fine, but simply defining an array doesn't do anything for you. You want to be able to use the array to make things easier for you.

**Example** The radio station KBRK is conducting a survey asking people to rate five different songs. Songs are rated on a scale of 1 to 5, where 1 equals change the station when it comes on, and 5 equals turn up the volume when it comes on. If listeners had not heard the song or didn't care to comment on it, a 9 was entered for that song. The following are the data collected:

| City | Age | wj | kt | tr | filp | ttr |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Albany | 54 | 3 | 9 | 4 | 4 | 9 |
| Richmond | 33 | 2 | 9 | 3 | 3 | 3 |
| Oakland | 27 | 3 | 9 | 4 | 2 | 3 |
| Richmond | 41 | 3 | 5 | 4 | 5 | 5 |
| Berkeley | 18 | 4 | 4 | 9 | 3 | 2 |

The listener’s city of residence, age, and their responses to all five songs are listed. The following program changes all the 9s to missing values. (The variables are named using the first letters of the words in the song’s title.)

```
* Change all 9s to missing values;
DATA songs;
INFILE 'c:\MyRawData\KBRK.dat';
INPUT City $ 1-15 Age wj kt tr filp ttr;
ARRAY song (5) wj kt tr filp ttr;
DO i = 1 TO 5;
IF song(i) = 9 THEN song(i) = .;
END;
RUN;
PROC PRINT DATA = songs;
TITLE 'KBRK Song Survey';
RUN;
```

An array, SONG, is defined as having five variables, the same five variables that appear in the INPUT statement representing the five songs. Next comes an iterative DO statement. All statements between the DO statement and the END statement are executed, in this case, five times, once for each variable in the array.

The variable I is used as an index variable and is incremented by 1 each time through the DO loop. The first time through the DO loop, the variable I has a value of 1 and the IF statement would read IF song(1)=9 THEN song(1)=., which is the same as IF wj=9 THEN wj=.. The second time through, I has a value of 2 and the IF statement would read IF song(2)=9 THEN song(2)=.,, which is the same as IF kt=9 THEN kt=.. This continues through all five variables in the array.

Here are the results:

**KBRK Song Survey**

| Obs | City | Age | wj | kt | tr | filp | ttr | i |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Albany | 54 | 3 | . | 4 | 4 | . | 6 |
| 2 | Richmond | 33 | 2 | . | 3 | 3 | 3 | 6 |
| 3 | Oakland | 27 | 3 | . | 4 | 2 | 3 | 6 |
| 4 | Richmond | 41 | 3 | 5 | 4 | 5 | 5 | 6 |
| 5 | Berkeley | 18 | 4 | 4 | . | 3 | 2 | 6 |

Notice that the array members SONG(1) to SONG(5) did not become part of the data set, but the variable I did. You could have written five IF statements instead of using arrays and accomplished the same result. In this program it would not have made a big difference, but if you had 100 songs in your survey instead of five, then using arrays would clearly be a better solution.

# 3.12 Using Shortcuts for Lists of Variable Names

While writing SAS programs, you will often need to write a list of variable names. If you only have a handful of variables, you might not feel a need for a shortcut. But if, for example, you need to define an array with 100 elements, you might be a little grumpy after typing in the 49th variable name knowing you still have 51 more to go. You might even think, “There must be an easier way.” Well, there is.

You can use an abbreviated list of variable names almost anywhere you can use a regular variable list. In functions, abbreviated lists must be preceded by the keyword OF (for example, SUM(OF Cat8 - Cat12)). Otherwise, you simply replace the regular list with the abbreviated one.

**Numbered range lists** Variables which start with the same characters and end with consecutive numbers can be part of a numbered range list. The numbers can start and end anywhere as long as the number sequence between is complete. For example, the following INPUT statement shows a variable list and its abbreviated form:

| Variable list | Abbreviated list |
| --- | --- |
| `INPUT Cat8 Cat9 Cat10 Cat11 Cat12;` | `INPUT Cat8 - Cat12;` |

**Name range lists** Name ranges depend on the internal order, or position, of the variables in the SAS data set. This is determined by the order of appearance of the variables in the DATA step. For example, given the following DATA step, the internal variable order would be Y A C H R:

```
DATA example;
   INPUT y a c h r;
   b = c + r;
RUN;
```

To specify a name range list, put the first variable, then two hyphens, then the last variable. The following PUT statements show the variable list and its abbreviated form using a named range:

| Variable list | Abbreviated list |
| --- | --- |
| `PUT y a c h r b;` | `PUT y -- b;` |

If you are not sure of the internal order, you can find out using PROC CONTENTS with the POSITION option. The following program will list the variables in the permanent SAS data set DISTANCE sorted by position:

```
LIBNAME mydir 'c:\MySASLib';
PROC CONTENTS DATA = mydir.distance POSITION;
RUN;
```

Use caution when including name range lists in your programs. Although they can save on typing, they may also make your programs more difficult to understand and debug.

**Name prefix lists** Variables which start with the same characters can be part of a name prefix list, and can be used in some SAS statements and functions. For example:

| Variable list | Abbreviated list |
| --- | --- |
| `DogBills = SUM(DogVet,DogFood,Dog_Care);` | `DogBills = SUM(OF Dog:);` |
