
Your program should prompt the user for the purchase price, the down payment, the annual interest rate, and the total number of payments (usually 36, 48, or 60). It should then display the amount borrowed and the monthly payment including a dollar sign and two decimal places.

- 2. Write two functions, one that displays a circle and one that displays a trapezium. Use these functions to write a complete C program from the following outline:

```
int
main( void )
{
   /* Draw circle. */
   /* Draw trapezium */
   /* Display one blank line */
   /* Draw circle. */
   /* Draw trapezium */
}
```

- 3. Write a program that prompts the user to enter the radius of the circular base of a cone and the slant height of the cone. The program must compute the total surface area of a right circular cone and display it back to the user. (Hint: π will be used in the equation to calculate the total surface area and hence, you may have to use an appropriate value for it.)

- 4. For any integer n > 0, n! is defined as the product n × (n − 1) × (n − 2) ... × 2 × 1. 0! is defined to be 1. It is sometimes useful to have a closed-form definition instead; for this purpose, an approximation can be used. R.W. Gosper proposed the following such approximation formula:

![](img/e2e5ec857f54673e4aa2136a3f11f564_188_0.png)

Create a program that prompts the user to enter an integer n, uses Gosper's formula to approximate n!, and then displays the result. The message displaying the result should look something like this:

```
5! equals approximately 119.97003
```

Your program will be easier to debug if you use some intermediate values instead of trying to compute the result in a single expression. If you are not getting the correct results, then you can compare the results of your intermediate values to what you get when you do the calculations by hand. Use at least two intermediate variables—one for 2n + 1/3 and one for √(2n + 1/3)π. Display each of these variables to simplify debugging. Be sure to use a named constant for PI, and use the approximation 3.14159265. Test the program on nonnegative integers less than 8.

- 5. Given the value of the monthly payment obtained in Programming Project 1 and a certain hourly income of the student, write a program that calculates how many hours the student will need to work so as to pay every month's payment towards the laptop.

- 6. Four track stars have entered the mile race at the Penn Relays. Write a program that scans in the race time in minutes and seconds (seconds) for a runner and computes and displays the speed in feet per second (fps) and in meters per second (mps). (Hints: There are 5,280 feet in one mile, and one kilometer equals 3,282 feet.) Write and call a function that displays instructions to the program user. Run the program for each star's data.

| Minutes | Seconds |
|---|---|
| 3 | 52.83 |
| 3 | 59.83 |
| 4 | 00.03 |
| 4 | 16.22 |

- 7. In shopping for a new house, you must consider several factors. In this problem the initial cost of the house, the estimated annual fuel costs, and the annual tax rate are available. Write a program that will determine the total cost of a house after a five-year period and run the program for each of the following sets of data.

| Initial House Cost | Annual Fuel Cost | Tax Rate |
|---|---|---|
| 67,000 | 2,300 | 0.025 |
| 62,000 | 2,500 | 0.025 |
| 75,000 | 1,850 | 0.020 |

To calculate the house cost, add the initial cost to the fuel cost for five years, then add the taxes for five years. Taxes for one year are computed by multiplying the tax rate by the initial cost. Write and call a function that displays instructions to the program user.

- 8. A bullet train slows from a speed of 200 mi/hr to 150 mi/hr in one minute. Write a computer program that calculates the bullet train's constant rate of acceleration and determines how long the bullet train will take to come to rest, given an initial speed of 200 mi/hr. (Hint: Use the equation

$a = \frac{v_f - v_i}{t}$

where a is acceleration, t is time interval, vi is initial velocity, and vf is final velocity.) Write and call a function that displays instructions to the program user and a function that computes a given t, vf, vi and a.

- 9. An epidemic of a new strain of flu (i.e., one for which a vaccine is not available) begins with a single case on a college campus of 40,000 faculty, staff, and students. Three days later a second case is reported, and in the following days the reported cases are as shown in the table below. The day of the initial case report is noted as day 0.

| Day # | 0 | 3 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|
| Total # cases | 1 | 2 | 3 | 4 | 5 | 7 | 9 | 11 | 15 |

A math professor observes that the number of cases seems to be increasing by about 28% per day and proposes the following model to predict the total number of cases by day number x:

```
Cases(x) = \frac{40000}{1 + 39999(e^{-0.24681x})}
```

Write a function that implements this model. Test your function with a main function that prompts the user three times to enter a day number and then calculates and displays the number of cases predicted for each day number entered.

Sample run:

```
PLU EPIDEMIC PREDICTIONS BASED ON ELAPSED DAYS SINCE FIRST
CASE REPORT

Enter day number>> 7
By day 7, model predicts 5 cases total.

Enter day number>> 10
By day 10, model predicts 11 cases total.

Enter day number>> 20
By day 20, model predicts 138 cases total.
```

- 10. Write a program to take a depth (in kilometers) inside the earth as input data; compute and display the temperature at this depth in degrees Celsius and degrees Fahrenheit. The relevant formulas are

```
Celsius = 10 (depth) + 20
Fahrenheit = 1.8 (Celsius) + 32
```

Include two functions in your program. Function celsius_at_depth should compute and return the Celsius temperature at a depth measured in kilometers. Function fahrenheit should convert a Celsius temperature to Fahrenheit.

- 11. The ratio between successive speeds of a six-speed gearbox (assuming that the gears are evenly spaced to allow for whole teeth) is

```
\sqrt[5]{M/m}
```

where M is the maximum speed in revolutions per minute and m is the minimum speed. Write a function speeds_ratio that calculates this ratio for any maximum and minimum speeds. Write a main function that prompts for maximum and minimum speeds (rpm), calls speeds_ratio to calculate the ratio, and displays the results in a sentence of the form

The ratio between successive speeds of a six-speed gearbox with maximum speed ___ rpm and minimum speed ___ rpm is ___.

- 12. Write a program that calculates the speed of sound (a) in air in a given temperature T (°F). Formula to compute the speed in ft/sec: a = 1086 \sqrt{\frac{5T + 297}{247}}

Be sure your program does not lose the fractional part of the quotient in the formula shown. As part of your solution, write and call a function that displays instructions to the program user.

- 13. After studying the population growth of Gotham City in the last decade of the 20th century, we have modeled Gotham City's population function as P(t) = 52.966 + 2.184t

where t is years after 1990, and P is population in thousands. Thus, P(0) represents the population in 1990, which was 52.966 thousand people. Write a program that defines a function named population that predicts Gotham City's population in the year provided as an input argument. Write a program that calls the function and interacts with the user as follows:

```
Enter a year after 1990: 2015
Predicted Gotham City population for 2015 (in thousands):
107.566
```

## Graphics Projects

- 14. Use graphics functions in programs that draw a rocket ship (triangle over rectangle over intersecting lines), a male stick figure (circle over rectangle over intersecting lines), and a female stick figure standing on the head of a male stick figure.

- 15. Write a graphics program that draws your first and last initials as block letters in different colors. Write separate functions that draw each letter. The position of each letter and its color should be function arguments.

- 16. Read in five values that represent the monthly amount spent on budget categories: food, clothing, transportation, entertainment, and rent. Write a program that displays a bar graph showing these values. In a bar graph, the height of each bar is proportional to the value it represents. Use a different color for each bar. (Hint: Multiply each value by the scale factor getmaxy() / maxExpense, where maxExpense is the largest possible expense.)

- 17. Redo Programming Project 16 using a pie chart. For the pie chart, the arc length of each section should be proportional to the amount it represents. Use a different fill pattern and color for each section.
