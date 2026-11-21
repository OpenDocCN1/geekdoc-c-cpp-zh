You may need “AM” or “PM” from the user’s input by reading in two character values. (Display 2.3 illustrates character input.) Characters can be compared just like numbers. For example, if the variable a_char is of type char, then (a_char == 'A') is a Boolean expression that evaluates to true if a_char contains the letter A.

![](bbox=[0.08, 0.19, 0.18, 0.26])

+   8. Do Programming Project 11 from Chapter 3 except write a function named containsDigit that determines if a number contains a particular digit. The header should look like:

```
bool containsDigit(int number, int digit);
```

If number contains digit, then the function should return true. Otherwise, the function should return false. Your program should use this function to find the closest numbers that can be entered on the keypad.

+   9. Your sports league uses the following lottery system to select draft picks for the four worst teams in the league:

+   - The last place team gets 20 balls in an urn.
+   - The second-to-last place team gets 10 balls in the urn.
+   - The third-to-last place team gets 6 balls in the urn
+   - The fourth-to-last place team gets 4 balls in the urn.

To determine the first pick in the draft a ball is selected at random. The team owning that ball gets the first pick. The ball is then put back in the urn.

To determine the second pick in the draft a ball is selected at random. If the ball belongs to the team that got the first pick then it is put back in and the process repeats until a ball is selected that does not belong to the first pick.

To determine subsequent picks in the draft the process repeats until a ball is selected that belongs to a team that has not already been chosen.

Write a function that takes as input which of the four teams have already been granted picks, simulates selecting a ball from the urn according to the lottery rules, and returns the team that belongs to the selected ball. Write get to choose how to design your function to perform these actions. Write a main function that outputs the draft order (e.g., a possible order is: second-to-last picks 1, last place picks 2, third-to-last picks 3, and fourth-to-last picks 4). If you change the random seed then the order should differ if you run the program multiple times.

For a slightly harder version of the problem, allow the user to input the names of the four teams. The program should then output the team names in the draft order.