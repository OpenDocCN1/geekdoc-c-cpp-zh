
## Chapter Quiz

### Figure 11.5 SAS Data Set Work.Invest: Executing DO Loop until Capital >= $50,000

| | Year | Capital |
|---|---|---|
| 1 | 10 | 35062.33 |

In this case, the DO loop stops executing after 10 iterations, and the value of Capital never reaches 50000. If you increase the amount added to Capital each year to 4000, the DO loop stops executing after the eighth iteration when the value of Capital exceeds 50000.

```
data work.invest;
do year=1 to 10 until (Capital>=50000);
capital+4000;
capital=capital*.10;
end;
run;
```

### Figure 11.6 SAS Data Set Work.Invest: Increase Amount Added to Capital Using a DO Loop

| | year | Capital |
|---|---|---|
| 1 | 8 | 50317.91 |

The UNTIL and WHILE expressions in an iterative DO statement function similarly to the DO UNTIL and DO WHILE statements. As shown in the following syntax, both statements require a valid SAS expression that is enclosed in parentheses.

```
DO index-variable=start TO stop BY increment UNTIL(expression);
DO index-variable=start TO stop BY increment WHILE(expression);
```

The UNTIL expression is evaluated at the bottom of the DO loop. Therefore, the DO loop always executes at least once. The WHILE expression is evaluated before the execution of the DO loop. As a result, if the condition is initially false, the DO loop never executes.

### Chapter Quiz

Select the best answer for each question. Check your answers using the answer key in the appendix.

- 1. Which statement is false regarding the use of DO loops?
- a. They can contain conditional clauses.
- b. They can generate multiple observations.
- c. They can be used to combine DATA and PROC steps.
- d. They can be used to read data.

- 2. During each execution of the following DO loop, the value of Earned is calculated and is added to its previous value. How many times does this DO loop execute?

```
data work.earnings;
Amount=1000;
Rate=.075/12;
do month=1 to 12;
Earned= (amount+earned)*rate;
end;
run;
```

- a. 0
- b. 1
- c. 12
- d. 13

- 3. On January 1 of each year, $5,000 is invested in an account. Complete the DATA step below to determine the value of the account after 15 years if a constant interest rate of 10% is invested.

```
data work.invest;
...
Capital+5000;
capital+(capital*.10);
end;
run;
```

- a. do count=1 to 15;
- b. do count=1 to 15 by 10%;
- c. do count=1 to capital;
- d. do count=capital to (capital*.10);

- 4. In the data set Work.Invest, what would be the stored value for Year?

```
data work.invest;
do year=1990 to 2004;
Capital+5000;
capital+(capital*.10);
end;
run;
```

- a. missing
- b. 1990
- c. 2004
- d. 2005

- 5. Which of the following statements is false regarding the program shown below?

```
data work.invest;
do year=1990 to 2004;
Capital+5000;
capital+(capital*.10);
output;
end;
run;
```

- a. The OUTPUT statement writes current values to the data set immediately.
- b. The last value for Year in the new data set is 2005.
- c. The OUTPUT statement overrides the automatic output at the end of the DATA step.
- d. The DO loop performs 15 iterations.

- 6. How many observations will the data set Work.Earn contain?

```
data work.earn;
Value=2000;
do year=1 to 20;
   Interest=value*.075;
   Value+Interest;
   output;
end;
run;
```

- a. 0
- b. 1
- c. 19
- d. 20

- 7. Which of the following would you use to compare the result of investing $4,000 a year for five years in three different banks that compound interest monthly? Assume a fixed rate for the five-year period.
- a. DO WHILE statement
- b. nested DO loops
- c. DO UNTIL statement
- d. a DO group

- 8. Which statement is false regarding DO UNTIL statements?
- a. The condition is evaluated at the top of the loop, before the enclosed statements are executed.
- b. The enclosed statements are always executed at least once.
- c. SAS statements in the DO loop are executed until the specified condition is true.
- d. The DO loop must have a closing END statement.

- 9. Select the DO WHILE statement that would generate the same result as the program below.

```
data work.invest;
capital=100000;
do until(Capital gt 500000);
   Year+1;
   capital+(capital*.10);
end;
run;
```

- a. do while(Capital ge 500000);
- b. do while(Capital=500000);
- c. do while(Capital le 500000);
- d. do while(Capital>500000);

- 10. In the following program, complete the statement so that the program stops generating observations when Distance reaches 250 miles or when 10 gallons of fuel have been used.

```
data work.go250;
set cert.cars;
do gallons=1 to 10 ... ;
   Distance=gallons*mpg;
   output;
end;
run;
```

- a. while(Distance<=250)
- b. when (Distance>250)
- c. over (Distance le 250)
- d. until (Distance=250)

## Chapter 12 SAS Formats and Informats

- Applying SAS Formats and Informats ........................ 211
- Temporarily Assigning Formats to Variables ................ 211
- Specifying SAS Formats .................................... 213
- Field Widths .............................................. 213
- Decimal Places ............................................ 214
- Examples: Data Values and Formats ......................... 214
- The FORMAT Procedure ...................................... 215
- Definitions ............................................... 215
- A Word about PROC FORMAT .................................. 215
- The PROC FORMAT Statement ................................. 216
- Permanently Storing Your Formats .......................... 216
- Defining a Unique Format .................................. 217
- The VALUE Statement ....................................... 217
- Specifying Value Ranges ................................... 218
- Associating User-Defined Formats with Variables ........... 219
- How SAS Finds Format Catalogs ............................. 219
- Assigning Formats to Variables ............................ 220
- Displaying User-Defined Formats ........................... 221
- Chapter Quiz . . . . . . . . . . . . . . . . . . . . . . . 224

### Applying SAS Formats and Informats

### Temporarily Assigning Formats to Variables

In your SAS reports, formats control how the data values are displayed. To make data values more understandable when they are displayed in your procedure output, you can use the FORMAT statement, which associates formats with variables.

Formats affect only how the data values appear in output, not the actual data values as they are stored in the SAS data set.

Syntax, FORMAT statement:
FORMAT variable(s) format-name;
- variable(s) is the name of one or more variables whose values are to be written according to a particular pattern
- format-name specifies a SAS format or a user-defined format that is used to write out the values.
Tip: The FORMAT statement applies only to the PROC step in which it appears.

You can use a separate FORMAT statement for each variable, or you can format several variables (using either the same format or different formats) in a single FORMAT statement.

### Table 12.1 Formats That Are Used to Format Data

| FORMAT Statement | Description | Example |
|---|---|---|
| format date mmddyy8.; | associates the format MMDDYY8. with the variable Date | 01/06/17 |
| format net comma5.0 gross comma8.2; | associates the format COMMA5.0 with the variable Net and the format COMMA8.2 with the variable Gross | 1,234 5,678.90 |
| format net gross dollar9.2; | associates the format DOLLAR9.2 with both variables, Net, and Gross | $1,234.00 $5,678.90 |

For example, the FORMAT statement below writes values of the variable Fee using dollar signs, commas, and no decimal places.

```
proc print data=cert.admit;
   var actlevel fee;
   where actlevel='HIGH';
   format fee dollar4.;
run;
```

### Figure 12.1 FORMAT Statement Output

| Obs | ActLevel | Fee |
|---|---|---|
| 1 | HIGH | $85 |
| 2 | HIGH | $125 |
| 6 | HIGH | $125 |
| 11 | HIGH | $150 |
| 14 | HIGH | $125 |
| 18 | HIGH | $85 |
| 20 | HIGH | $150 |
