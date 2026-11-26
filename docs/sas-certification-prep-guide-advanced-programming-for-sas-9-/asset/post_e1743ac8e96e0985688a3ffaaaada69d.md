
| WHERE Statement | Available Index |
| :--- | :--- |
| where delivery_date='02jul2000'd and product_id='20010400106'; | composite index defined on the following variables: |
| | • Order_Date (first key variable) |
| | • Delivery_Date (second key variable) |
| | • Product_ID (third key variable) |

In this situation, SAS cannot use the index for optimization at all because the WHERE statement does not reference the first key variable.

## Identifying Conditions That Can Be Optimized

In addition to containing key variables, WHERE conditions must meet other requirements in order to be candidates for optimization. SAS considers using an index only for WHERE conditions that contain certain operators and functions. Therefore, the next step for SAS is to consider the operators and functions in the conditions that contain key variables.

## Requirements for Optimizing a Single WHERE Condition

SAS considers using an index for a WHERE condition that contains any of the following operators and functions:

**Note:** For all of the following examples, assume that the data set has simple indexes on the variables Quarter, Date_ID, and Region.

| Operator | Example |
| :--- | :--- |
| comparison operators and the IN operator | where quarter = '1999Q1'; where date_id < '03JUL2000'd; where quarter in ('1999Q2', '1999Q3'); |
| comparison operators with NOT | where quarter ne '1999Q1'; where quarter not in ('1999Q1', '1999Q4'); |
| comparison operators with the colon modifier You can add a colon modifier (:) to any comparison operator to compare only a specified prefix of a character string. The colon modifier cannot be used with PROC SQL; use the LIKE operator instead. | where quarter =: '1998'; |
| CONTAINS operator | where quarter contains 'Q4'; |
| fully bounded range conditions that specify both an upper and lower limit, which includes the BETWEEN-AND operator | where '01Jan1999'd <= date_id <= '31Dec1999'd; where date_id between '01Jan1999'd and '31Dec1999'd |

| Operator | Example |
|---|---|
| pattern-matching operator LIKE | where quarter like 'Q%'; |
| IS NULL, or IS MISSING operator | where quarter is null;<br>where quarter is missing; |

| Function | Example |
|---|---|
| TRIM function | where trim(region) = 'Queensland'; |
| SUBSTR function in the form of WHERE SUBSTR (variable,position,length)='string'; with these conditions:<br>- position = 1<br>- length is less than or equal to the length of variable<br>- length is equal to the length of the string. | where substr(quarter,2,4) = '1998'; |

**CAUTION:**
Most but not all of the requirements listed above also apply to compound optimization. Requirements for compound optimization are covered later in this chapter.

## WHERE Conditions That Cannot Be Optimized

SAS does not use an index to process a WHERE condition that contains any of the elements listed below.

**Note:** For all of the following examples, assume that the data set has simple indexes on the variables `Date_ID`, `Quarter`, and `Quantity`.

| Element in WHERE Condition | Example |
|---|---|
| any function other than TRIM or SUBSTR | where weekday(date_id)=2; |
| a SUBSTR function that searches a string beginning at any position after the first | where substr(quarter,6,1)='1'; |
| the sounds-like operator (=*) | where quarter=*'19000'; |
| arithmetic operators | where quantity=quantity*4; |
| a variable-to-variable condition | where quantity gt threshold; |

## Requirements for Compound Optimization

Most of the same operators that are acceptable for optimizing a single condition are also acceptable for compound optimization. However, compound optimization has special requirements for the operators that appear in the WHERE expression:

- The WHERE conditions must be connected by using either the AND operator or, if all conditions refer to the same variable, the OR operator.
- At least one of the WHERE conditions that contains a key variable must contain the EQ or IN operator.

## Example: Compound Optimization

Suppose your program contains the following WHERE statement, which selects all people whose name is John Smith. The WHERE statement contains two conditions, each of which references a different variable:

```
where lastname eq 'Smith' and firstname eq 'John';
```

Suppose Lastname is the first key variable and Firstname is the second key variable in a compound index. This WHERE statement meets all requirements for compound optimization:

- The WHERE expression references at least the first two key variables in one composite index.
- The two WHERE conditions are connected by the AND operator.
- At least one of the conditions contains the EQ operator.

If the two conditions in the WHERE statement are reversed, as shown below, the statement still meets all requirements for compound optimization. The order in which the key variables appear does not matter.

```
where firstname eq 'John' and lastname eq 'Smith';
```

Now suppose that the conditions in the WHERE statement are joined by the operator OR instead of AND:

```
where firstname eq 'John' or lastname eq 'Smith';
```

These conditions cannot be optimized because they are joined by OR but they do not reference the same variable.

## Estimating the Number of Observations

### Overview

It is more efficient to use indexed access for a small subset and to use sequential access for a large subset. Therefore, after identifying any available indexes and evaluating the conditions in the WHERE expression, SAS estimates the number of observations that will be qualified by the index. Whether SAS uses an index depends on the percentage of observations that are qualified (the size of the subset relative to the size of the data set), as shown below:

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_887_0.png)

- If the subset is less than 3% of the data set, direct access is almost certainly more efficient than sequential access, and SAS will use an index. In this situation, SAS does not go to compare probable resource usage.
- If the subset is between 3% and 33% of the data set, direct access is likely to be more efficient than sequential access, and SAS will probably use an index.
- If the subset is greater than 33% of the data set, it is less likely that direct access is more efficient than sequential access, and SAS might or might not use an index.

When multiple indexes exist, SAS selects the one that appears to produce the fewest qualified observations (the smallest subset). SAS does this even when each index returns a subset that is less than 3% of the data set.

## Printing Centile Information

To help SAS estimate the number of observations that would be selected by a WHERE expression, each index stores 21 statistics called cumulative percentiles, or centiles. Centiles provide information about the distribution of values for the indexed variable.

Understanding the distribution of values in a data set can help you improve the efficiency of WHERE processing in your programs. You can print centile information for an indexed data file by specifying the CENTILES option in either of these places:

- the CONTENTS procedure
- the CONTENTS statement in the DATASETS procedure.

```
PROC CONTENTS <options>;
RUN;
PROC DATASETS <options>;
CONTENTS <options>;
QUIT;
```

### Example

The following SAS program prints centile information for the data set Company.Organization:

```
proc contents data=company.organization centiles;
run;
```

Partial output from this program is shown below. As indicated on the left, an index is defined on the variable Employee_ID. The 21 centile values are listed on the right.

### Figure 24.1 Partial PROC CONTENTS Output

| # | Index | Unique Option | Owned by IC | Update Centiles | Current Update Percent | # of Unique Values | Variables |
|---|---|---|---|---|---|---|---|
| 1 | Employee_ID | YES | YES | 5 | 0 | 1049 | 120101 |
| | | | | | | | 120152 |
| | | | | | | | 120205 |
| | | | | | | | 120257 |
| | | | | | | | 120310 |
| | | | | | | | 120382 |
| | | | | | | | 120415 |
| | | | | | | | 120467 |
| | | | | | | | 120520 |
| | | | | | | | 120572 |
| | | | | | | | 120625 |
| | | | | | | | 120677 |
| | | | | | | | 120729 |
| | | | | | | | 120782 |
| | | | | | | | 120834 |
| | | | | | | | 120887 |
| | | | | | | | 120939 |
| | | | | | | | 120982 |
| | | | | | | | 121044 |
| | | | | | | | 121097 |
| | | | | | | | 99999999 |

The 21 centile values consist of the following:

| Position in List | Value Shown in Output Above | Description |
|---|---|---|
| 1 (first) | 120101 | the minimum value of the indexed variable (0% of values are lower than this value) |
