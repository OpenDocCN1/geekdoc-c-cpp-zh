# Output 13.2 Partial Output of Work.NewHires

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

# Output 13.3 Partial Output of PROC CONTENTS Work.NewHires

| # | Variable | Type | Len | Format | Informat |
|---|---|---|---|---|---|
| 3 | Company | Char | 30 | $30. | $30. |
| 4 | Country | Char | 31 | $31. | $31. |
| 5 | Date_of_Birth | Num | 8 | MMDDYY10. | MMDDYY10. |
| 2 | Hire_Date | Num | 8 | MMDDYY10. | MMDDYY10. |
| 1 | Name | Char | 20 | $20. | $20. |

# The DATEw. Informat

The DATEw. informat reads date values in the form ddmmmyy or ddmmmyyyy.

```
Syntax, date value with DATEw. informat:
ddmmmyy or ddmmmyyyy
```

+   - dd is an integer from 01 to 31, representing the day.
+   - mmm is the first three letters of the month's name.
+   - yy or yyyy is an integer that represents the year.

Blanks or other special characters can appear between the day, month, and year, as long as you increase the width of the informat to include these delimiters. Here are some date expressions that you can read using the DATEw. informat: