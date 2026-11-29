| Informats | Input data | INPUT statement | Results |
| :--- | :--- | :--- | :--- |
| ANYYDTDT Ew. | 1jan1961<br>01/01/61 | INPUT Day ANYYDTDT E10. ; | 366 |
| DATE E w. | 1jan1961 | INPUT Day DATE E10. ; | 366 |
| DDMMYY w. | 01.01.61 | INPUT Day DDMMYY8. ; | 366 |
| JULIAN w. | 61001 | INPUT Day JULIAN7. ; | 367 |
| MMDDYY w. | 01-01-61 | INPUT Day MMDDYY8. ; | 366 |

| Functions | Example | Result | Example | Results |
| :--- | :--- | :--- | :--- | :--- |
| DATEJUL | a=60001;<br>x=DATEJUL(a); | x=0 | a=60365;<br>y=DATEJUL(a); | y=364 |
| DAY | a=MDY (4, 18, 2012);<br>x=DAY (a); | x=18 | a=MDY (9, 3, 60);<br>y=DAY (a); | y=3 |
| MDY | x=MDY (1, 1, 1960); | x=0 | m=2; d=1; y=60;<br>Date=MDY (m, d, y); | Date=31 |
| MONTH | a=MDY (4, 18, 2012);<br>x=MONTH (a); | x=4 | a=MDY (9, 3, 60);<br>y=MONTH (a); | y=9 |
| QTR | a=MDY (4, 18, 2012);<br>x=QTR (a); | x=2 | a=MDY (9, 3, 60);<br>y=QTR (a); | y=3 |
| TODAY | x=today (); | x=today's date | y=TODAY (-1); | y=yesterday's date |
| WEEKDAY | x=MDY (4, 13, 2012);<br>x=WEEKDAY (a); | x=6 | a=MDY (4, 18, 2012);<br>y=WEEKDAY (a); | y=4 |
| YEAR | x=MDY (4, 13, 2000);<br>x=YEAR (a); | x=2000 | a=MDY (1, 1, 1960);<br>y=YEAR (a); | y=1960 |
| YRDIF | x=MDY (4, 13, 2000);<br>b=MDY (4, 13, 2012);<br>x=YRDIF (a, b, 'AGE'); | x=12 | a=MDY (4, 13, 2000);<br>b=MDY (8, 13, 2012);<br>y=YRDIF (a, b, 'AGE'); | y=12.3342 |

| Formats | Input data | PUT statement14 | Results |
| :--- | :--- | :--- | :--- |
| DATE E w. | 366 | PUT Birth DATE7. ;<br>PUT Birth DATE9. ; | 01JAN61<br>01JAN1961 |
| EURDFDD w. | 366 | PUT Birth EURDFDD8. ;<br>PUT Birth EURDFDD10. ; | 01.01.61<br>01.01.1961 |
| JULIAN w. | 366 | PUT Birth JULIAN5. ;<br>PUT Birth JULIAN7. ; | 61001<br>1961001 |
| MMDDYY w. | 366 | PUT Birth MMDDYY6. ;<br>PUT Birth MMDDYY10. ; | 010161<br>01/01/1961 |
| WEEKDATE E w. | 366 | PUT Birth WEEKDATE9. ;<br>PUT Birth WEEKDATE29. ; | Sunday<br>Sunday, January 1, 1961 |
| WORDDATE E w. | 366 | PUT Birth WORDDATE12. ;<br>PUT Birth WORDDATE18. ; | Jan 1, 1961<br>January 1, 1961 |

> 13 A SAS date value is the number of days since January 1, 1960.

> 14 Formats can be used in PUT statements and PUT functions in DATA steps, and in FORMAT statements in either DATA or PROC steps.