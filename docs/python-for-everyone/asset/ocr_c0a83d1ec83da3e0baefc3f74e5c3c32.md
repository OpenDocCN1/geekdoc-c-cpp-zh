# ### P3.25 Write a program that computes taxes for the following schedule.

| If your status is Single and if the taxable income is over | but not over | the tax is | of the amount over |
|---|---|---|---|
| $0 | $8,000 | 10% | $0 |
| $8,000 | $32,000 | $800 + 15% | $8,000 |
| $32,000 | | $4,400 + 25% | $32,000 |
| If your status is Married and if the taxable income is over | but not over | the tax is | of the amount over |
| $0 | $16,000 | 10% | $0 |
| $16,000 | $64,000 | $1,600 + 15% | $16,000 |
| $64,000 | | $8,800 + 25% | $64,000 |

P3.26 Unit conversion. Write a unit conversion program that asks the users from which unit they want to convert (fl. oz, gal, oz, lb, in, ft, mi) and to which unit they want to convert (ml, l, g, kg, mm, cm, m, km). Reject incompatible conversions (such as gal → km). Ask for the value to be converted, then display the result:

```
Convert from? ga
Convert to? ml
Value? 2.5
2.5 gal = 9463.5 ml
```

P3.27 A year with 366 days is called a leap year. Leap years are necessary to keep the calendar synchronized with the sun because the earth revolves around the sun once every 365.25 days. Actually, that figure is not entirely precise, and for all dates after 1582 the Gregorian correction applies. Usually years that are divisible by 4 are leap years, for example 1996. However, years that are divisible by 100 (for example, 1900) are not leap years, but years that are divisible by 400 are leap years (for example, 2000). Write a program that asks the user for a year and computes whether that year is a leap year. Use a single if statement and Boolean operators.

P3.28 Roman numbers. Write a program that converts a positive integer into the Roman number system. The Roman number system has digits

+   I 1
+   V 5
+   X 10
+   L 50
+   C 100
+   D 500
+   M 1,000

Numbers are formed according to the following rules:
a. Only numbers up to 3,999 are represented.
b. As in the decimal system, the thousands, hundreds, tens, and ones are expressed separately.