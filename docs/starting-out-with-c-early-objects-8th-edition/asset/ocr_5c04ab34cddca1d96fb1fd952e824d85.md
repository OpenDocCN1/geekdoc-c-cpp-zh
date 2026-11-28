# ## 4. Kinetic Energy

In physics, an object that is in motion is said to have kinetic energy. The following formula can be used to determine a moving object's kinetic energy:

KE = 1/2 mv^2

The variables in the formula are as follows: KE is the kinetic energy in joules, m is the object's mass in kilograms, and v is the object's velocity in meters per second.

Write a function named kineticEnergy that accepts an object's mass (in kilograms) and velocity (in meters per second) as arguments. The function should return the amount of kinetic energy that the object has. Demonstrate the function by calling it in a program that asks the user to enter values for mass and velocity.

# ## 5. Winning Division

Write a program that determines which of a company's four divisions (Northeast, Southeast, Northwest, and Southwest) had the greatest sales for a quarter. It should include the following two functions, which are called by main.

+   - double getSales() is passed the name of a division. It asks the user for a division's quarterly sales figure, validates that the input is not less than 0, then returns it. It should be called once for each division.

+   - void findHighest() is passed the four sales totals. It determines which is the largest and prints the name of the high grossing division, along with its sales figure.

# ## 6. String Compare

You know that the == operator can be used to test if two string objects are equal. However, you will recall that they are not considered equal, even when they hold the exact same letters, if the cases of any letters are different. So, for example, if name1 = "Jack" and name2 = "JACK", they are not considered the same. Write a program that asks the user to enter two names and stores them in string objects. It should then report whether or not, ignoring case, they are the same.

To help the program accomplish its task, it should use two functions in addition to main, upperCaseIt() and sameString(). Here are their function headers.

```
string upperCaseIt(string s)
Boolean sameString (string s1, string s2)
```

The sameString function, which receives the two strings to be compared, will need to call upperCaseIt for each of them before testing if they are the same. The upperCaseIt function should use a loop so that it can call the toupper function for every character in the string it receives before returning it back to the sameString function.

# ## 7. Lowest Score Drop

+   - Write a program that calculates the average of a group of test scores, where the lowest score in the group is dropped. It should use the following functions:

+   - void getScore() should ask the user for a test score, store it in a reference parameter variable, and validate that it is not lower than 0 or higher than 100. This function should be called by main once for each of the five scores to be entered.