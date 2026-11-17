P3.24 Write a program that asks the user to enter a month (1 for January, 2 for February, and so on) and then prints the number of days in the month. For February, print “28 or 29 days”.

Enter a month: 5
30 days

Do not use a separate if/else branch for each month. Use Boolean operators.

P3.25 A year with 366 days is called a leap year. A year is a leap year if it is divisible by four (for example, 1980), except that it is not a leap year if it is divisible by 100 (for example, 1900); however, it is a leap year if it is divisible by 400 (for example, 2000). There were no exceptions before the introduction of the Gregorian calendar on October 15, 1582 (1500 was a leap year). Write a program that asks the user for a year and computes whether that year is a leap year.

P3.26 Add error handling to Exercise P3.2. If the user does not enter a number when expected, or provides an invalid unit for the altitude, print an error message and end the program.

Engineering P3.27 Write a program that prompts the user for a wavelength value and prints a description of the corresponding part of the electromagnetic spectrum, as given in Table 7.

![](bbox=[0.11, 0.43, 0.34, 0.52])

| Type | Wavelength (m) | Frequency (Hz) |
|---|---|---|
| Radio Waves | > 10^-1 | < 3 x 10^9 |
| Microwaves | 10^-3 to 10^-1 | 3 x 10^9 to 3 x 10^11 |
| Infrared | 7 x 10^-7 to 10^-3 | 3 x 10^11 to 4 x 10^14 |
| Visible light | 4 x 10^-7 to 7 x 10^-7 | 4 x 10^14 to 7.5 x 10^14 |
| Ultraviolet | 10^-8 to 4 x 10^-7 | 7.5 x 10^14 to 3 x 10^16 |
| X-rays | 10^-11 to 10^-8 | 3 x 10^16 to 3 x 10^19 |
| Gamma rays | < 10^-11 | > 3 x 10^19 |

Engineering P3.28 Repeat Exercise P3.27, modifying the program so that it prompts for the frequency instead.

Engineering P3.29 Repeat Exercise P3.27, modifying the program so that it first asks the user whether the input will be a wavelength or a frequency.

Engineering P3.30 A minivan has two sliding doors. Each door can be opened by either a dashboard switch, its inside handle, or its outside handle. However, the inside handles do not work if a child lock switch is activated. In order for the sliding doors to open, the gear shift must be in park, and the master unlock switch must be activated. (This book’s author is the long-suffering owner of just such a vehicle.)

![](bbox=[0.73, 0.79, 0.92, 0.9])