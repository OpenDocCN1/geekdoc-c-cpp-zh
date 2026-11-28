In the formula, weight is measured in pounds and height is measured in inches. Enhance the program so it displays a message indicating whether the person has optimal weight, is underweight, or is overweight. A person’s weight is considered to be optimal if his or her BMI is between 18.5 and 25. If the BMI is less than 18.5, the person is considered to be underweight. If the BMI value is greater than 25, the person is considered to be overweight.

# 9. Change for a Dollar Game

Create a change-counting game that gets the user to enter the number of coins required to make exactly one dollar. The program should let the user enter the number of pennies, nickels, dimes, and quarters. If the total value of the coins entered is equal to one dollar, the program should congratulate the user for winning the game. Otherwise, the program should display a message indicating whether the amount entered was more than or less than one dollar.

# 10. Fat Percentage Calculator

One gram of fat has 9 calories. If you know the number of fat grams in a particular food, you can use the following formula to calculate the number of calories that come from fat in that food:

```
Calories from fat = Fat grams x 9
```

If you know the food’s total calories, you can use the following formula to calculate the percentage of calories from fat:

```
Percentage of calories from fat = Calories from fat / Total calories
```

+   Create an application that allows the user to enter:
+   * The total number of calories for a food item
+   * The number of fat grams in that food item

+   The application should calculate and display:
+   * The number of calories from fat
+   * The percentage of calories that come from fat

Also, the application’s form should have a CheckBox that the user can check if he or she wants to know whether the food is considered low fat. (If the calories from fat are less than 30% of the total calories of the food, the food is considered low fat.)

Use the following test data to determine if the application is calculating properly:

| Calories and Fat | Percentage Fat |
|---|---|
| 200 calories, 8 fat grams | Percentage of calories from fat: 36% |
| 150 calories, 2 fat grams | Percentage of calories from fat: 12% (a low-fat food) |
| 500 calories, 30 fat grams | Percentage of calories from fat: 54% |

Note: Make sure the number of calories and fat grams are not less than 0. Also, the number of calories from fat cannot be greater than the total number of calories. If that happens, display an error message indicating that either the calories or fat grams were incorrectly entered.

# 11. Time Calculator

Create an application that lets the user enter a number of seconds and works as follows:

+   * There are 60 seconds in a minute. If the number of seconds entered by the user is greater than or equal to 60, the program should display the number of minutes in that many seconds.