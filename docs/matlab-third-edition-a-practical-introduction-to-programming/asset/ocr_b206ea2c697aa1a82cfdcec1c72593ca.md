```
>> areaMenu
Menu
1. Cylinder
2. Circle
3. Rectangle
Please choose one: 2
Enter the radius of the circle: 4.1
The area is 52.81

>> areaMenu
Menu
1. Cylinder
2. Circle
3. Rectangle
Please choose one: 3
Enter the length: 4
Enter the width: 6
The area is 24.00
```

+   28. Modify the areaMenu script to use a **switch** statement to decide which area to calculate.

+   29. Modify the areaMenu script (either version) to use the built-in **menu** function instead of printing the menu choices.

+   30. Write a script that prompts the user for a value of a variable x. Then, it uses the **menu** function to present choices between sin(x), 'cos(x)', and 'tan(x)'. The script will print whichever function of x the user chooses. Use an **if-else** statement to accomplish this.

+   31. Modify the previous script to use a **switch** statement instead.

+   32. Write a function that will receive one number as an input argument. It will use the **menu** function that will display 'Choose a function' and will have buttons labeled 'ceil', 'round', and 'sign'. Using a **switch** statement, the function will calculate and return the requested function (e.g., if 'round' is chosen, the function will return the rounded value of the input argument).

+   33. Modify the function in Exercise 32 to use a nested **if-else** statement instead.

+   34. Write a script that will prompt the user for a string and then print whether it was empty or not.

+   35. Write a function called makemat that will receive two row vectors as input arguments; from them create and return a matrix with two rows. You may not assume that the length of the vectors is known. Also, the vectors may be of different lengths. If that is the case, add 0's to the end of one vector first to make it as long as the other. For example, a call to the function might be:

```
>>makemat([1:4, 2:7])
ans =
 1  2  3  4  0  0
 2  3  4  5  6  7
```