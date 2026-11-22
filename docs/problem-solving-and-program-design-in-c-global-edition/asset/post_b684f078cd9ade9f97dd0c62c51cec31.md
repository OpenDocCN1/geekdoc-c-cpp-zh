
Project 1 in Chapter 3. This payment must be rounded to the nearest cent. After the payment has been rounded to the nearest cent, the program will write to the output file n lines showing how the debt is paid off. Each month part of the payment is the monthly interest on the principal balance, and the rest is applied to the principal. Because the payment and each month's interest are rounded, the final payment will be a bit different and must be calculated as the sum of the final interest payment and the final principal balance. Here is a sample table for a $1,000 loan borrowed at a 9% annual interest rate and paid back over 6 months.

| Principal | $1,000.00 | Payment | $171.07 |
| Annual interest | 9.0% | Term | 6 months |
| Payment | Interest | Principal | Principal Balance |
| 1 | 7.50 | 163.57 | 836.43 |
| 2 | 6.27 | 164.80 | 671.63 |
| 3 | 5.04 | 166.03 | 505.60 |
| 4 | 3.79 | 167.28 | 338.32 |
| 5 | 2.54 | 168.53 | 169.79 |
| 6 | 1.27 | 169.79 | 0.00 |
| Final payment | $171.06 | | |

- 4. a. Write a program that will count the number of odd values and the number of even values in a collection of N numbers. Get the value of N before scanning each value in the collection of N numbers. b. Modify your program to compute and display each of the following in a collection of N numbers: the sum of odd values, the sum of even values, the square of the sum of odd values, and the square of the sum of even values.

- 5. The greatest common divisor (gcd) of two integers is the product of the integers' common factors. Write a program that inputs two numbers and implements the following approach to finding their gcd. We will use the numbers -252 and 735. Working with the numbers' absolute values, we find the remainder of one divided by the other.

```
0
735 | 252
    0
  -----
    252
```

Now we calculate the remainder of the old divisor divided by the remainder found.

```
  2
252|735
  504
  ---
  231
```

We repeat this process until the remainder is zero.

```
  1       11
231|252 21|231
  231     21
  ---     21
  21      ---
  21      21
  ---     ---
   0
```

The last divisor (21) is the gcd.

![](img/e2e5ec857f54673e4aa2136a3f11f564_328_0.png)

- 6. The Environmental Awareness Club of BigCorp International is proposing that the company subsidize at $0.08 per passenger-kilometer the commuting costs of employees who form carpools that meet a prescribed minimum passenger efficiency. Passenger efficiency P (in passenger-kilometers per liter) is defined as

```
P = ns/l
```

where n is the number of passengers, s is the distance traveled in kilometers, and l is the number of liters of gasoline used.

Write a program that processes an input file of data on existing carpools (carpool.txt), creating an output file effi.txt containing a table of all carpools that meet the passenger efficiency minimum. The input file begins with a number that is the minimum passenger efficiency. Each carpool is represented by a data line containing three numbers: the number of people in the carpool, the total commuting distance per five-day week, and the number of liters of gasoline consumed in a week of commuting. The data file ends with a line of zeros. Write your results with this format:

### CARPOOLS MEETING MINIMUM PASSENGER EFFICIENCY OF 25 PASSENGER KM/L

| Passengers | Weekly Commute (km) | Gasoline Consumption(L) | Efficiency (pass km/L) | Weekly Subsidy($) |
|---|---|---|---|---|
| 4 | 75 | 11.0 | 27.3 | 24.00 |
| 2 | 60 | 4.5 | 26.7 | 19.60 |
| . . . | | | | |

- 7. a. Write a program to process a collection of the speeds of vehicles. Your program should count and print the number of vehicles moving at a high speed (90 miles/hour or higher), the number of vehicles moving at a medium speed (50–90 miles/hour), and the number of vehicles moving at a slow speed (less than 50 miles/hour). It should also display the category of each vehicle. Test your program on the following data: Speed of vehicles (in miles): 43 23 54 57 68 67 51 90 33 22 11 88 34 52 75 12 78 32 89 14 65 67 97 53 10 47 34

- b. Modify your program to display the average speed of a vehicle (a real number) at the end of the run.

- 8. Write a program to process weekly employee time cards for all employees of an organization. Each employee will have three data items: an identification number, the hourly wage rate, and the number of hours worked during a given week. Each employee is to be paid time and a half for all hours worked over 40. A tax amount of 3.625% of gross salary will be deducted. The program output should show the employee’s number and net pay. Display the total payroll and the average amount paid at the end of the run.

- 9. Suppose you own a beer distributorship that sells Piels (ID number 1), Coors (ID number 2), Bud (ID number 3), and Iron City (ID number 4) by the case. Write a program to
  - a. Get the case inventory for each brand for the start of the week.
  - b. Process all weekly sales and purchase records for each brand.
  - c. Display out the final inventory.

Each transaction will consist of two data items. The first item will be the brand ID number (an integer). The second will be the amount purchased (a positive integer value) or the amount sold (a negative integer value). For now you may assume that you always have sufficient foresight to prevent depletion of your inventory for any brand. (Hint: Your data entry should begin with four values representing the case inventories, followed by the transaction values.)

- 10. The pressure of a gas changes as the volume and temperature of the gas vary. Write a program that uses the Van der Waals equation of state for a gas,

\( (P + \frac{an^2}{V^2}) (V - bn) = nRT \)

to create a file that displays in tabular form the relationship between the pressure and the volume of n moles of carbon dioxide at a constant absolute temperature (T). P is the pressure in atmospheres and V is the volume in liters. The Van der Waals constants for carbon dioxide are a = 3.592 L² · atm/mol² and b = 0.0427 L/mol. Use 0.08206 L · atm/mol · K for the gas constant R. Inputs to the program include n, the Kelvin temperature, the initial and final volumes in milliliters, and the volume increment between lines of the table. Your program will output a table that varies the volume of the gas from the initial to the final volume in steps prescribed by the volume increment. Here is a sample run:

Please enter at the prompts the number of moles of carbon dioxide, the absolute temperature, the initial volume in milliliters, the final volume, and the increment volume between lines of the table.

Quantity of carbon dioxide (moles) > 0.02
Temperature (kelvin) > 300
Initial volume (milliliters) > 400
Final volume (milliliters) > 600
Volume increment (milliliters) > 50

### Output File

0.0202 moles of carbon dioxide at 300 kelvin

| Volume (ml) | Pressure (atm) |
| --- | --- |
| 400 | 1.2246 |
| 450 | 1.0891 |
| 500 | 0.9807 |
| 550 | 0.8918 |
| 600 | 0.8178 |

- 11. A concrete channel to bring water to Crystal Lake is being designed. It will have vertical walls and be 15 feet wide. It will be 10 feet deep, have a slope of .0015 feet/foot, and a roughness coefficient of .014. How deep will the water be when 1000 cubic feet per second is flowing through the channel?

To solve this problem, we can use Manning's equation

$$Q = \frac{1.486}{N} AR^{2/3} S^{1/2}$$

where Q is the flow of water (cubic feet per second), N is the roughness coefficient (unitless), A is the area (square feet), S is the slope (feet/foot), and R is the hydraulic radius (feet).

The hydraulic radius is the cross-sectional area divided by the wetted perimeter. For square channels like the one in this example,

$$Hydraulic radius = depth \times width / (2.0 \times depth + width)$$

To solve this problem, design a program that allows the user to guess a depth and then calculates the corresponding flow. If the flow is too little, the user should guess a depth a little higher; if the flow is too high, the user should guess a depth a little lower. The guessing is repeated until the computed flow is within 0.1% of the flow desired.

To help the user make an initial guess, the program should display the flow for half channel depth. Note the example run:

```
At a depth of 5.0000 feet, the flow is 641.3255 cubic feet per second.

Enter your initial guess for the channel depth
when the flow is 1000.0000 cubic feet per second
Enter guess> 6.0

Depth: 6.0000 Flow: 825.5906 cfs Target: 1000.0000 cfs
Difference: 174.4094 Error: 17.4409 percent
Enter guess> 7.0

Depth: 7.0000 Flow: 1017.7784 cfs Target: 1000.0000 cfs
Difference: -17.7784 Error: -1.7778 percent

Enter guess> 6.8
```

- 12. The table below lists approximations in meters of the longest wavelengths in each region of the electromagnetic spectrum. The final column gives these lengths as they would be represented in C scientific notation. You can see that the "E" would be read as "times 10 to the power." Numbers in this format can be used as constants. They can be scanned in using the %lf placeholder. However, to output a number in scientific notation, use the %e placeholder. Note that visible light makes up a tiny fraction of the full spectrum. Write a program that repeatedly prompts the user to enter a wavelength in scientific notation (or zero to quit) and displays for each entry the wavelength and the region of the spectrum into which it falls. Note that zero is used as a sentinel, so no region should be displayed when the user enters zero.

### Regions of the Electromagnetic Spectrum

| | Longest Wavelength | C Scientific Notation |
|---|---|---|
| gamma ray | 3 x 10^-11 m | 3E-11 |
| X-ray | 3 x 10^-9 m | 3E-9 |
| ultraviolet | 4 x 10^-7 m | 4E-7 |
| visible | 7 x 10^-7 m | 7E-7 |
| infrared | 1.4 x 10^-3 m | 1.4E-3 |
| microwave | 0.1 m | 1.0E-1 |
| radio wave | longer | |
