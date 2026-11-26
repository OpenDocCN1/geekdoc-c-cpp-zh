
## Example

The following step is identical to the last example except that the order of the SET statements has been reversed:

```
data work.profit2;
 set sasuser.sale2000(keep=routeid flightid date
   revlist revbusiness revecon revcargo)
   key=flightdate;
 set sasuser.dmunder;
 Profit=sum(revlist, revbusiness, revecon, revcargo,
   -expenses);
 run;
```

On the first iteration of this DATA step, there are no values for the key values in the PDV when SAS encounters the SET statement with the KEY= option. Therefore, SAS does not know what to look up in the index, and no observation is read from the Sasuser.Sale2000 data set. SAS proceeds to the second SET statement, reads an observation from the Sasuser.Dmunder data set, and writes the values to the PDV and to the Work.Profit2 data set.

Since no data was read from the Sasuser.Sale2000 data set, there are missing values in the first observation of the output data set. Also, if you examine the values for Revlist, RevBusiness, RevEcon and RevCargo in Work.Profit2 and compare them with the values for these variables in Work.Profit, you will notice that there are differences between these two data sets.

Remember that the values in the PDV are not reinitialized after each iteration of the DATA step. On the second iteration of the DATA step, SAS uses the values from the first observation of Sasuser.Dmunder to match an observation from Sasuser.Sale2000. But before these values are written to the Work.Profit2 data set, a new observation is read from Sasuser.Dmunder and written to the PDV. Therefore, none of the observations in Work.Profit2 actually contains correctly matched data from the two input data sets.

You have seen how to use a SET statement with the KEY= option in conjunction with a second SET statement to create a data set that combines data from matching observations of two input data sets. Remember that when you use multiple SET statements, the variables in the PDV are not reinitialized when the second SET statement is executed. This can lead to problems in the output data set.

Suppose SAS reads an observation from the first input data set on the second iteration of the DATA step (that is, when _N_=2) and does not find a matching observation in the second input data set. Because the DATA step has already iterated once, and the values in the PDV have not been reinitialized, there are already values in the PDV for all variables. Therefore, the resulting observation in the output data set will contain values from the second observation of the first input data set, combined with values from the first observation of the second input data set.

## Example

If you examine the Work.Profit output data set closely, you will notice that the final observation in the output data set contains values for several variables that are identical to values in the previous observation. This duplication of data is incorrect, although the error might not be obvious.

The error in the output data set is caused by a data error in one of the input data sets. If you examine the Sasuser.Dmunder data set closely, you will find that all of the values for FlightID begin with the characters IA10 except the value in the last observation of the data set. Instead, the value for FlightID in the last observation begins with the characters IA11. This is a data error. Because of the data error, when the DATA step executes SAS will not be able to find a matching observation in Sasuser.Sale2000 for the last observation in Sasuser.Dmunder, and will write an observation to the output data set that contains data from the last observation in Sasuser.Dmunder and data from the previous DATA step iteration for Sasuser.Sale2000.

The SAS log provides an additional indication that the final observation in the output data set contains nonmatching data. The observation that contains unmatched data is printed to the log. As you can see in the log sample below, the unmatched observation includes an _ERROR_ variable whose value is 1, which indicates that there is an error. The _N_ variable indicates the iteration of the DATA step in which the error occurred.

### Table 15.8 SAS Log

FlightID=IA11802 RouteID=0000108 Date=30DEC2008 Expenses=3720
Revlist=1770 RevBusiness=. RevEcon=5292 RevCargo=1940 Profit=4782

_ERROR_=1 _IORC_=1230015 _N_=57
NOTE: There were 57 observations read from the data set
      SASUSER.DUNDER.
NOTE: The data set WORK.PROFIT has 57 observations and 9 variables.
NOTE: DATA statement used (Total process time):
      real time         0:38 seconds
      cpu time          0.04 seconds

You could check the SAS log for observations that contain errors in order to ensure that your output data set does not contain bad data, but there is a better way. Notice that the observation that is printed in the SAS log above also contains a variable named _IORC_. You can use the value of the _IORC_ variable to prevent the observations that contain errors from being written to your output data set.

## The _IORC_ Variable

When you use the KEY= option, SAS creates an automatic variable named _IORC_, which stands for INPUT/OUTPUT Return Code. You can use _IORC_ to determine whether the index search was successful. If the value of _IORC_ is zero, SAS found a matching observation. If the value of _IORC_ is not zero, SAS did not find a matching observation.

> Note: The _IORC_ variable is also automatically created when you use the MODIFY statement with the KEY= option in the DATA step.

In the previous section, you saw an example in which a data error was included in the output data set and was written to the SAS log. To prevent writing the data error to the log (and to your output data set)

- check the value of _IORC_ to determine whether a match has been found
- set _ERROR_ to 0 if there is no match
- delete the nonmatching data or write the nonmatching data to an errors data set.

## Example

The following example uses the Flightdate index to combine data from Sasuser.Sale2000 with data from Sasuser.Dmunder, and writes the combined data to a new data set named Work.Profit3. If any unmatched observations are read from Sasuser.Dmunder, the resulting combined observation will be written to Work.Errors. No observations should be written to the SAS log.

```
data work.profit3 work.errors;
set sasuser.dmunder;
set sasuser.sale2000(keep=routeid flightid date revlist
revbusiness revecon revcargo) key=flightdate;
if _iorc_ = 0 then do;
Profit=sum(revlist, revbusiness, revecon, revcargo,
-expenses);
output work.profit3;
end;
else do;
_error_=0;
output work.errors;
end;
run;
```

If you examine the results from the program above, you will notice that there is one less observation in the Work.Profit3 output data set than there was in the Work.Profit output data set. The extra observation has been written to the Work.Errors data set because it contains a data error.

## Using a Transactional Data Set

### Overview

Sometimes, rather than just combining data from two data sets, you might want to update the data in one data set with data that is stored in another data set. That is, you might want to update a master data set by overwriting certain values in it with values that are stored in a transactional data set.

For example, suppose the data set MyLib.Empmaster contains some information that is outdated. You have the current data stored in another data set named MyLib.Empchanges. MyLib.Empmaster contains 148 observations, and MyLib.Empchanges contains six observations. The variable EmpID contains unique values in both data sets.

A partial listing of MyLib.Empmaster and the full listing of MyLib.Empchanges is shown below. Notice that there is one observation in each data set with a value of 1065 for EmpID, and that the values of JobCode and Salary are different in this observation.

### Table 15.9 MyLib.Empmaster (Partial Listing)

| DateOfBirth | DateOfHire | EmpID | Gender | JobCode | Salary |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 05MAR1957 | 30MAR1990 | 1009 | M | TA1 | $40,432 |
