would report a recidivism rate of 28.6%. Although three of the seven offenders were rearrested, only two were rearrested within the 3-year period counted in this statistic.

| Offender ID | Month of Release | Year of Release | Month of Rearrest | Year of Rearrest |
| :--- | :--- | :--- | :--- | :--- |
| 91152 | 10 | 2009 | 11 | 2012 |
| 83347 | 2 | 2012 | 0 | 0 |
| 60291 | 7 | 2011 | 9 | 2011 |
| 55520 | 8 | 2013 | 0 | 0 |
| 48275 | 6 | 2010 | 7 | 2013 |
| 36925 | 3 | 2009 | 0 | 0 |
| 76477 | 4 | 2013 | 0 | 0 |

Your main function should prompt the user to enter the name of a file containing the offender records. It should open the file and call a function to load the data into the five arrays, call a second function to display the data entered, and then call the recidivism function. Display the rate returned as a percentage with one decimal place. You may assume there are no more than 20 offender records, but use a constant macro to represent this number so it would be easy to modify your program to accommodate a far larger database.

+   8. Generate a table that indicates the rainfall for the city of Plainview and compares the current year's rainfall for the city with the rainfall from the previous year. Display some summary statistics that will indicate both the annual rainfall for each pair and the average monthly rainfall for each year. The input data will consist of 12 pairs of numbers. The first number in each pair will be the current year's rainfall for a month, and the second number will be what fell during the same month the previous year. The first data pair will represent January, the second will be February, and so forth. If you assume the data begin

```
3.2 4 (for January)
2.2 1.6 (for February)
```

the output should resemble the following:

| | January | February | March ... |
| :--- | :--- | :--- | :--- |
| This year | 3.2 | 2.2 | |
| Last year | 4.0 | 1.6 | |
| Total rainfall this year: | 35.7 | | |
| Total rainfall last year: | 42.8 | | |
| Average monthly rainfall for this year: | 3.6 | | |
| Average monthly rainfall for last year: | 4.0 | | |