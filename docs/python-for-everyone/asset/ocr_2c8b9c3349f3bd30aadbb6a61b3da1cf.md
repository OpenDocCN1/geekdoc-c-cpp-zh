# Business P5.28

A non-governmental organization needs a program to calculate the amount of financial assistance for needy families. The formula is as follows:

+   - If the annual household income is between $30,000 and $40,000 and the household has at least three children, the amount is $1,000 per child.
+   - If the annual household income is between $20,000 and $30,000 and the household has at least two children, the amount is $1,500 per child.
+   - If the annual household income is less than $20,000, the amount is $2,000 per child.

Implement a function for this computation. Write a program that asks for the household income and number of children for each applicant, printing the amount returned by your function. Use -1 as a sentinel value for the input.

# Business P5.29

In a social networking service, a user has friends, the friends have other friends, and so on. We are interested in knowing how many people can be reached from a person by following a given number of friendship relations. This number is called the “degree of separation”: one for friends, two for friends of friends, and so on. Because we do not have the data from an actual social network, we will simply use an average of the number of friends per user.

![](bbox=[0.72, 0.3, 0.92, 0.41])

```
def reachablePeople(degree, averageFriendsPerUser)
```

Use that function in a program that prompts the user for the desired degree and average, and then prints the number of reachable people. This number should include the original user.

# Business P5.30

Having a secure password is a very important practice, when much of our information is stored online. Write a program that validates a new password, following these rules:

+   - The password must be at least 8 characters long.
+   - The password must have at least one uppercase and one lowercase letter.
+   - The password must have at least one digit.

Write a program that asks for a password, then asks again to confirm it. If the passwords don’t match or the rules are not fulfilled, prompt again. Your program should include a function that checks whether a password is valid.

# Science P5.31

You are designing an element for a control panel that displays a temperature value between 0 and 100. The element’s color should vary continuously from blue (when the temperature is 0) to red (when the temperature is 100). Write a function colorForValue(temperature) that returns color value for the given temperature. Colors are encoded as red/green/blue values, each between 0 and 255. The three colors are combined into a single integer, using the formula

```
color = 65536 × red + 256 × green + blue
```

Each of the intermediate colors should be fully saturated; that is, it should be on the outside of the color cube, along the path that goes from blue through cyan, green, and yellow to red.