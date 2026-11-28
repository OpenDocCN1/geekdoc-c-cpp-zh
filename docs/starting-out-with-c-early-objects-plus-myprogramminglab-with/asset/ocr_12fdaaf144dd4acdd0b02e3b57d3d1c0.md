+   - The cost of the paint
+   - The labor charges
+   - The total cost of the paint job

Input validation: The program should not accept a value less than 1 or more than 12 for the number of rooms or a value less than 100 for the square footage of a room. It should also not accept a value less than $10.00 or more than $25.00 for the price of a gallon of paint.

![](bbox=[0.06, 0.33, 0.13, 0.43])

# Programming Challenges

# 1. Markup

Write a program that asks the user to enter an item's wholesale cost and its markup percentage. It should then display the item's retail price. For example:

+   - If an item's wholesale cost is 5.00 and its markup percentage is 100%, then the item's retail price is 10.00.
+   - If an item's wholesale cost is 5.00 and its markup percentage is 50%, then the item's retail price is 7.50.

The program should have a function named calculateRetail that receives the wholesale cost and the markup percentage as arguments and returns the retail price of the item.

# 2. Celsius Temperature Table

The formula for converting a temperature from Fahrenheit to Celsius is

$C = \frac{5}{9}(F - 32)$

where F is the Fahrenheit temperature and C is the Celsius temperature. Write a function named celsius that accepts a Fahrenheit temperature as an argument. The function should return the temperature, converted to Celsius. Demonstrate the function by calling it in a loop that displays a table of the Fahrenheit temperatures 0 through 20 and their Celsius equivalents.

# 3. Falling Distance

The following formula can be used to determine the distance an object falls due to gravity in a specific time period:

$d = \frac{1}{2}gt^2$

The variables in the formula are as follows: d is the distance in meters, g is 9.8, and t is the time in seconds that the object has been falling.

Write a function named fallingDistance that accepts an object's falling time (in seconds) as an argument. The function should return the distance, in meters, that the object has fallen during that time interval. Write a program that demonstrates the function by calling it in a loop that passes the values 1 through 10 as arguments and displays the return value.