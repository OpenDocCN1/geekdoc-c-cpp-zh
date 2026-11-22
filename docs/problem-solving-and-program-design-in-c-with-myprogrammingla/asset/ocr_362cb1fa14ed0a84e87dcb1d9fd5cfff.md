students. Three days later a second case is reported, and in the following days the reported cases are as shown in the table below. The day of the initial case report is noted as day 0.

| Day # | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Total cases | 1 | 2 | 3 | 4 | 5 | 7 | 8 | 9 | 11 | 15 | | |

A math professor observes that the number of cases seems to be increasing by about 28% per day and proposes the following model to predict the total number of cases by day number x:

Cases(x) = \frac{40000}{1 + 39999(e^{-0.24681})}

Write a function that implements this model. Test your function with a main function that prompts the user three times to enter a day number and then calculates and displays the number of cases predicted for each day number entered.

Sample run:

```
PLU EPIDEMIC PREDICTIONS BASED ON ELAPSED DAYS SINCE FIRST CASE REPORT
Enter day number>> 7
By day 7, model predicts 5 cases total.
Enter day number>> 10
By day 10, model predicts 11 cases total.
Enter day number>> 20
By day 20, model predicts 138 cases total.
```

+   10. Write a program to take a depth (in kilometers) inside the earth as input data; compute and display the temperature at that depth in degrees Celsius and degrees Fahrenheit. The relevant formulas are

Celsius = 10 (depth) + 20 (Celsius temperature at depth in km)
Fahrenheit = 1.8 (Celsius) + 32

Include two functions in your program. Function celsius_at_depth should compute and return the Celsius temperature at a depth measured in kilometers. Function fahrenheit should convert a Celsius temperature to Fahrenheit.

+   11. The ratio between successive speeds of a six-speed gearbox (assuming that the gears are evenly spaced to allow for whole teeth) is

\sqrt[5]{M/m}

where M is the maximum speed in revolutions per minute and m is the minimum speed. Write a function speeds_ratio that calculates this ratio for any maximum and minimum speeds. Write a main function that prompts for maximum and minimum speeds (rpm), calls speeds_ratio to calculate the ratio, and displays the results in a sentence of the form