
In the MMDDYYw. informat, the month, day, and year fields can be separated by blanks or delimiters such as - or /. If delimiters are present, they must occur between all fields in the values. Remember to specify a field width that includes not only the month, day, and year values, but any delimiters as well. Here are some date expressions that you can read using the MMDDYYw. informat:

### Table 13.2 Date Expressions and Corresponding SAS Date Informats

| Date Expression | SAS Date Informat |
|---|---|
| 101517 | MMDDYY6. |
| 10/15/17 | MMDDYY8. |
| 10 15 17 | MMDDYY8. |
| 10-15-2017 | MMDDYY10. |

The DDMMYYw. informat and the YYMMDDw. informat are similar in that you can read the day, month, and year number with or without delimiters. The difference is the order of day, month, and year.

## Example: Reading Dates with Formats and Informats

The following example illustrates reading a CSV file with dates in MMDDYY10. informat.

```
proc import datafile='C:\Users\Student1\cert\new_hires.csv'
    out=newhires
    dbms=csv
    replace;
    getnames=yes;
run;

proc print data=work.newhires;
run;

proc contents data=work.newhires;
run;
```

### Output 13.2 Partial Output of Work.NewHires

| Obs | Name | Hire_Date | Company | Country | Date_of_Birth |
|---|---|---|---|---|---|
| 1 | Gisela S. Santos | 08/12/2017 | Pede Nunc Sed Limited | Micronesia | 08/21/1971 |
| 2 | Maxwell L. Cooley | 09/04/2017 | A LLP | Somalia | 04/30/1975 |
| 3 | Thane P. Obrien | 10/28/2017 | Consectetuer Limited | Jamaica | 04/23/1988 |
| 4 | Minerva C. Conley | 01/05/2018 | Feugiat Tellus Lorem Institute | Fiji | 02/18/1975 |
| 5 | Kylie R. Finch | 10/31/2017 | Magna Incorporated | Myanmar | 05/18/1973 |
| ... | ... more observations ... | ... | ... | ... | ... |
| 95 | Winifred K. Morales | 04/24/2018 | Fames Incorporated | Italy | 11/25/1975 |
| 96 | Thaddeus J. England | 03/26/2018 | Semper Auctor Corporation | Zambia | 12/21/1996 |
| 97 | Skyler O. George | 05/16/2018 | At Institute | Jamaica | 06/02/1986 |
| 98 | Kieran H. Tyler | 09/21/2017 | Vulputate Eu Ltd | Tuvalu | 02/14/1971 |
| 99 | Cairo F. Baldwin | 05/24/2018 | Amet LLP | Palau | 08/02/1973 |
| 100 | Robin U. Macias | 10/09/2017 | Elit Nullia LLP | Burkina Faso | 05/14/1982 |

### Output 13.3 Partial Output of PROC CONTENTS Work.NewHires

| # | Variable | Type | Len | Format | Informat |
|---|---|---|---|---|---|
| 3 | Company | Char | 30 | $30. | $30. |
| 4 | Country | Char | 31 | $31. | $31. |
| 5 | Date_of_Birth | Num | 8 | MMDDYY10. | MMDDYY10. |
| 2 | Hire_Date | Num | 8 | MMDDYY10. | MMDDYY10. |
| 1 | Name | Char | 20 | $20. | $20. |

## The DATEw. Informat

The DATEw. informat reads date values in the form ddmmmyy or ddmmmyyyy.

```
Syntax, date value with DATEw. informat:
ddmmmyy or ddmmmyyyy
```

- dd is an integer from 01 to 31, representing the day.
- mmm is the first three letters of the month's name.
- yy or yyyy is an integer that represents the year.

Blanks or other special characters can appear between the day, month, and year, as long as you increase the width of the informat to include these delimiters. Here are some date expressions that you can read using the DATEw. informat:

### Table 13.3 Date Expressions and Corresponding SAS Date Informats

| Date Expression | SAS Date Informat |
|---|---|
| 30May17 | DATE7. |
| 30May2017 | DATE9. |
| 30-May-2017 | DATE11. |

## The TIMEw. Informat

The TIMEw. informat reads values in the form hh:mm:ss.ss.

Syntax, values read with TIMEw. informat:

```
hh:mm:ss.ss
```

- hh is an integer from 00 to 23, representing the hour.
- mm is an integer from 00 to 59, representing the minute.
- ss.ss is an optional field that represents seconds and hundredths of seconds.

If you do not enter a value for ss.ss, a value of zero is assumed. Here are some examples of time expressions that you can read using the TIMEw. informat:

### Table 13.4 Time Expressions and Corresponding SAS Time Informats

| Time Expression | SAS Time Informat |
|---|---|
| 17:00:01.34 | TIME11. |
| 17:00 | TIME5. |

Note: Five is the minimum acceptable field width for the TIMEw. informat. If you specify a w value less than 5, you will receive an error message in the SAS log.

## The DATETIMEw. Informat

The DATETIMEw. informat reads expressions that consist of two parts, a date value and a time value, in the form: ddmmmyy hh:mm:ss.ss.

Syntax, values read with DATETIMEw. informat:

```
ddmmmyy hh:mm:ss.ss
```

- ddmmmyy is the date value, the same form as for the DATEw. informat
- The time value must be in the form hh:mm:ss.ss.
- hh is an integer from 00 to 23, representing the hour.
- mm is an integer from 00 to 59, representing the minute.
- ss.ss is an optional field that represents seconds and hundredths of seconds.
- The date value and time value are separated by a blank or other delimiter.

If you do not enter a value for ss.ss, a value of zero is assumed.

Note: In the time value, you must use delimiters to separate the values for hour, minutes, and seconds.

### Table 13.5 Date and Time Expressions and Corresponding SAS Datetime Informats

| Date and Time Expression | SAS Datetime Informat |
|---|---|
| 30May2017:10:03:17.2 | DATETIME20. |
| 30May17 10:03:17.2 | DATETIME18. |
| 30May2017/10:03 | DATETIME15. |

## Example: Using Dates and Times in Calculations

Suppose you work in the billing department of a small community hospital. In this example, you create a new SAS data set from the input data file that is referenced by the fileref Aprbills. A portion of the data file below shows the following patient data:

- last name
- date checked in
- date checked out
- daily room rate
- equipment cost

### Output 13.4 Unformatted Cert.AprBills Data Set

| | LastName | DateIn | DateOut | RoomRate | EquipCost |
|---|---|---|---|---|---|
| 1 | Akron | 21277 | 21282 | 175 | 298.4 |
| 2 | Brown | 21284 | 21304 | 125 | 326.7 |
| 3 | Carnes | 21299 | 21302 | 125 | 174.2 |
| 4 | Denison | 21283 | 21285 | 175 | 87.41 |
| 5 | Fields | 21287 | 21295 | 175 | 378.9 |
| 6 | Jamison | 21288 | 21296 | 125 | 346.2 |

```
data work.aprhospitalbills;
set cert.aprhospitalbills;
Days=dateout-datein+1;      /* 1 */
RoomCharge=days*roomrate;   /* 2 */
Total=roomcharge+equipcost; /* 3 */
run;
proc print data=work.aprhospitalbills;
format DateIn DateOut mmddyy8.; /* 4 */
run;
```

- 1. Create a new variable named Days and calculate how many days each patient was hospitalized. Since DateIn and DateOut are numeric variables, you can simply subtract to find the difference. However, the dates should be inclusive because patients are charged for both the first and last dates. Therefore, you must add 1 to the difference.
- 2. Create a new variable named RoomCharge by multiplying the number of Days by the RoomRate value.
- 3. To calculate the total cost for each patient, create a variable named Total whose value is the sum of RoomCharge and EquipCost.
- 4. Use the FORMAT statement to associate the format MMDDYY8. to the DateIn and DateOut variable.

### Output 13.5 PROC PRINT Output for Work.AprHospitalBills

| Obs | LastName | DateIn | DateOut | RoomRate | EquipCost | Days | RoomCharge | Total |
|---|---|---|---|---|---|---|---|---|
| 1 | Akron | 04/03/18 | 04/08/18 | 175 | 298.40 | 5 | 875 | 1173.40 |
| 2 | Brown | 04/10/18 | 04/30/18 | 125 | 326.70 | 20 | 2500 | 2826.70 |
| 3 | Carnes | 04/25/18 | 04/28/18 | 125 | 174.20 | 3 | 375 | 549.20 |
| 4 | Denison | 04/09/18 | 04/11/18 | 175 | 87.41 | 2 | 350 | 437.41 |
| 5 | Fields | 04/13/18 | 04/21/18 | 175 | 378.90 | 8 | 1400 | 1778.90 |
| 6 | Jamison | 04/14/18 | 04/22/18 | 125 | 346.20 | 8 | 1000 | 1346.20 |

## Displaying Date and Time Values with Formats

SAS stores date and time values as numeric values. You apply SAS formats to the data so that meaningful date and time values are displayed in reports.

## The WEEKDATEw. Format

Use the WEEKDATEw. format to write date values in a format that displays the day of the week, month, day, and year.
