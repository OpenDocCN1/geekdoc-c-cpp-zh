
Your program should print the full description of the card. For example,
Enter the card notation: Q5
Queen of Spades

## P3.12 When two points in time are compared, each given as hours (in military time, ranging from 0 to 23) and minutes, the following pseudocode determines which comes first.

```
If hour1 < hour2
    time1 comes first.
Else if hour1 and hour2 are the same
    If minute1 < minute2
        time1 comes first.
    Else if minute1 and minute2 are the same
        time1 and time2 are the same.
    Else
        time2 comes first.
Else
    time2 comes first.
```

Write a program that prompts the user for two points in time and prints the time that comes first, then the other time.

## P3.13 The following algorithm yields the season (Spring, Summer, Fall, or Winter) for a given month and day.

```
If month is 1, 2, or 9: season = "Winter"
Else if month is 4, 5, or 6: season = "Spring"
Else if month is 7, 8, or 9: season = "Summer"
Else if month is 10, 11, or 12: season = "Fall"
If month is divisible by 3 and day >= 21
    If season is "Winter": season = "Spring"
    Else if season is "Spring": season = "Summer"
    Else if season is "Summer": season = "Fall"
    Else season = "Winter"
```

![](img/a735f9b626e35f219906b2e4385b73b7_147_0.png)

Write a program that prompts the user for a month and day and then prints the season, as determined by this algorithm.

## P3.14 Write a program that reads in two floating-point numbers and tests whether they are the same up to two decimal places. Here are two sample runs.

```
Enter two floating-point numbers: 2.0 1.99998
They are the same up to two decimal places.
Enter two floating-point numbers: 2.0 1.98999
They are different.
```

## P3.15 Write a program to simulate a bank transaction. There are two bank accounts: checking and savings. First, ask for the initial balances of the bank accounts; reject negative balances. Then ask for the transactions; options are deposit, withdrawal, and transfer. Then ask for the account; options are checking and savings. Then ask for the amount; reject transactions that overdraw an account. At the end, print the balances of both accounts.

## P3.16 Write a program that reads in the name and salary of an employee. Here the salary will denote an _hourly_ wage, such as $9.25. Then ask how many hours the employee worked in the past week. Be sure to accept fractional hours. Any overtime work (over 40 hours per week) is paid at 150 percent of the regular rate. Compute the pay. Print a paycheck for the employee.

## P3.17 Write a program that prompts for the day and month of the user's birthday and then prints a horoscope. Make up fortunes for programmers, like this:

![](img/a735f9b626e35f219906b2e4385b73b7_148_0.png)

> Please enter your birthday (month and day): 6 16
> Gemini are experts at figuring out the behavior of complicated programs.
> You feel where bugs are coming from and then stay one step ahead. Tonight,
> your style wins approval from a tough critic.

Each fortune will contain the name of the astrological sign. (You will find the names and date ranges of the signs at a distressingly large number of sites on the Internet.)

## P3.18 Write a program that computes taxes for the following schedule:

| If your status is Single and if the taxable income is over | but not over | the tax is | of the amount over |
|---|---|---|---|
| $0 | $8,000 | 10% | $0 |
| $8,000 | $32,000 | $800 + 15% | $8,000 |
| $32,000 | | $4,400 + 25% | $32,000 |
| If your status is Married and if the taxable income is over | but not over | the tax is | of the amount over |
| $0 | $16,000 | 10% | $0 |
| $16,000 | $64,000 | $1,600 + 15% | $16,000 |
| $64,000 | | $8,800 + 25% | $64,000 |

## P3.19 The original U.S. income tax of 1913 was quite simple. The tax was

- 1 percent on the first $50,000.
- 2 percent on the amount over $50,000 up to $75,000.
- 3 percent on the amount over $75,000 up to $100,000.
- 4 percent on the amount over $100,000 up to $250,000.
- 5 percent on the amount over $250,000 up to $500,000.
- 6 percent on the amount over $500,000.

There was no separate schedule for single or married taxpayers. Write a program that computes the income tax according to this schedule.

## P3.20 The tax.cpp program uses a simplified version of the 2008 U.S. income tax schedule. Look up the tax brackets and rates for the current year, for both single and married filers, and implement a program that computes the actual income tax.

## P3.21 *Unit conversion.* Write a unit conversion program that asks the users from which unit they want to convert (fl oz, oz, gal, lb, in, ft, mi) and to which unit they want to convert (ml, l, g, kg, mm, cm, m, km). Reject incompatible conversions (such as gal → km). Ask for the value to be converted, then display the result:

```
Convert from? gal
Convert to? ml
Value? 2.5
2.5 gal = 9462.5 ml
```

## P3.22 Write a program that prompts the user to provide a single character from the alphabet. Print Vowel or Consonant, depending on the user input. If the user input is not a letter (between a and z or A and Z), or is a string of length > 1, print an error message.

## P3.23 *Roman numbers.* Write a program that converts a positive integer into the Roman number system. The Roman number system has digits

| I | 1 |
|---|---|
| V | 5 |
| X | 10 |
| L | 50 |
| C | 100 |
| D | 500 |
| M | 1,000 |

Numbers are formed according to the following rules. (1) Only numbers up to 3,999 are represented. (2) As in the decimal system, the thousands, hundreds, tens, and ones are expressed separately. (3) The numbers 1 to 9 are expressed as

| I | 1 |
|---|---|
| II | 2 |
| III | 3 |
| IV | 4 |
| V | 5 |
| VI | 6 |
| VII | 7 |
| VIII | 8 |
| IX | 9 |

As you can see, an I preceding a V or X is subtracted from the value, and you can never have more than three I's in a row. (4) Tens and hundreds are done the same way, except that the letters X, L, C and C, D, M are used instead of I, V, X, respectively.

![](img/a735f9b626e35f219906b2e4385b73b7_149_0.png)

Your program should take an input, such as 1978, and convert it to Roman numerals, MCMLXXVIII.

## P3.24 Write a program that asks the user to enter a month (1 for January, 2 for February, and so on) and then prints the number of days in the month. For February, print “28 or 29 days”.

Enter a month: 5
30 days

Do not use a separate if/else branch for each month. Use Boolean operators.

## P3.25 A year with 366 days is called a leap year. A year is a leap year if it is divisible by four (for example, 1980), except that it is not a leap year if it is divisible by 100 (for example, 1900); however, it is a leap year if it is divisible by 400 (for example, 2000). There were no exceptions before the introduction of the Gregorian calendar on October 15, 1582 (1500 was a leap year). Write a program that asks the user for a year and computes whether that year is a leap year.

## P3.26 Add error handling to Exercise P3.2. If the user does not enter a number when expected, or provides an invalid unit for the altitude, print an error message and end the program.

## Engineering P3.27 Write a program that prompts the user for a wavelength value and prints a description of the corresponding part of the electromagnetic spectrum, as given in Table 7.

![](img/a735f9b626e35f219906b2e4385b73b7_150_0.png)

| Type | Wavelength (m) | Frequency (Hz) |
|---|---|---|
| Radio Waves | > 10^-1 | < 3 x 10^9 |
| Microwaves | 10^-3 to 10^-1 | 3 x 10^9 to 3 x 10^11 |
| Infrared | 7 x 10^-7 to 10^-3 | 3 x 10^11 to 4 x 10^14 |
| Visible light | 4 x 10^-7 to 7 x 10^-7 | 4 x 10^14 to 7.5 x 10^14 |
| Ultraviolet | 10^-8 to 4 x 10^-7 | 7.5 x 10^14 to 3 x 10^16 |
| X-rays | 10^-11 to 10^-8 | 3 x 10^16 to 3 x 10^19 |
| Gamma rays | < 10^-11 | > 3 x 10^19 |

## Engineering P3.28 Repeat Exercise P3.27, modifying the program so that it prompts for the frequency instead.

## Engineering P3.29 Repeat Exercise P3.27, modifying the program so that it first asks the user whether the input will be a wavelength or a frequency.

## Engineering P3.30 A minivan has two sliding doors. Each door can be opened by either a dashboard switch, its inside handle, or its outside handle. However, the inside handles do not work if a child lock switch is activated. In order for the sliding doors to open, the gear shift must be in park, and the master unlock switch must be activated. (This book’s author is the long-suffering owner of just such a vehicle.)

![](img/a735f9b626e35f219906b2e4385b73b7_150_1.png)
