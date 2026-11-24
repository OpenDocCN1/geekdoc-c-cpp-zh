
## Business P5.28

A non-governmental organization needs a program to calculate the amount of financial assistance for needy families. The formula is as follows:

- If the annual household income is between $30,000 and $40,000 and the household has at least three children, the amount is $1,000 per child.
- If the annual household income is between $20,000 and $30,000 and the household has at least two children, the amount is $1,500 per child.
- If the annual household income is less than $20,000, the amount is $2,000 per child.

Implement a function for this computation. Write a program that asks for the household income and number of children for each applicant, printing the amount returned by your function. Use -1 as a sentinel value for the input.

## Business P5.29

In a social networking service, a user has friends, the friends have other friends, and so on. We are interested in knowing how many people can be reached from a person by following a given number of friendship relations. This number is called the “degree of separation”: one for friends, two for friends of friends, and so on. Because we do not have the data from an actual social network, we will simply use an average of the number of friends per user.

![](img/750b92790cdabe8df976962ba8bc905d_294_0.png)

```
def reachablePeople(degree, averageFriendsPerUser):
```

Use that function in a program that prompts the user for the desired degree and average, and then prints the number of reachable people. This number should include the original user.

## Business P5.30

Having a secure password is a very important practice, when much of our information is stored online. Write a program that validates a new password, following these rules:

- The password must be at least 8 characters long.
- The password must have at least one uppercase and one lowercase letter.
- The password must have at least one digit.

Write a program that asks for a password, then asks again to confirm it. If the passwords don’t match or the rules are not fulfilled, prompt again. Your program should include a function that checks whether a password is valid.

## Science P5.31

You are designing an element for a control panel that displays a temperature value between 0 and 100. The element’s color should vary continuously from blue (when the temperature is 0) to red (when the temperature is 100). Write a function colorForValue(temperature) that returns color value for the given temperature. Colors are encoded as red/green/blue values, each between 0 and 255. The three colors are combined into a single integer, using the formula

```
color = 65536 × red + 256 × green + blue
```

Each of the intermediate colors should be fully saturated; that is, it should be on the outside of the color cube, along the path that goes from blue through cyan, green, and yellow to red.

![](img/750b92790cdabe8df976962ba8bc905d_295_0.png)

You need to know how to *interpolate* between values. In general, if an output y should vary from c to d as an input x varies from a to b, then y is computed as follows:

```
z = (x - a) / (b - a)
y = c(1 - z) + dz
```

If the temperature is between 0 and 25 degrees, interpolate between blue and cyan, whose (red, green, blue) components are (0, 0, 255) and (0, 255, 255). For temperature values between 25 and 50, interpolate between (0, 255, 255) and (0, 255, 0), which represents the color green. Do the same for the remaining two path segments.

You need to interpolate each color separately and then combine the interpolated colors to a single integer.

Be sure to use appropriate helper functions to solve your task.

## Science P5.32

In a movie theater, the angle \(\theta\) at which a viewer sees the picture on the screen depends on the distance x of the viewer from the screen. For a movie theater with the dimensions shown in the picture below, write a function that computes the angle for a given distance.

![](img/750b92790cdabe8df976962ba8bc905d_295_1.png)

Next, provide a more general function that works for theaters with arbitrary dimensions.

## Science P5.33

The effective focal length f of a lens of thickness d that has surfaces with radii of curvature R1 and R2 is given by

```
\frac{1}{f} = (n - 1) \left[ \frac{1}{R_1} - \frac{1}{R_2} + \frac{(n - 1)d}{n R_1 R_2} \right]
```

where n is the refractive index of the lens medium. Write a function that computes f in terms of the other parameters.

![](img/750b92790cdabe8df976962ba8bc905d_295_2.png)

## Science P5.34

A laboratory container is shaped like the frustum of a cone:

![](img/750b92790cdabe8df976962ba8bc905d_296_0.png)

Write functions to compute the volume and surface area, using these equations:

\( V = \frac{1}{3}\pi h(R_1^2 + R_2^2 + R_1 R_2) \)

\( S = \pi(R_1 + R_2)\sqrt{(R_2 - R_1)^2 + b^2} + \pi R_1^2 \)

## Science P5.35

Electric wire, like that in the photo, is a cylindrical conductor covered by an insulating material. The resistance of a piece of wire is given by the formula

![](img/750b92790cdabe8df976962ba8bc905d_296_1.png)

\( R = \frac{\rho L}{A} = \frac{4\rho L}{\pi d^2} \)

where \(\rho\) is the resistivity of the conductor, and \(L\), \(A\), and \(d\) are the length, cross-sectional area, and diameter of the wire. The resistivity of copper is \(1.678 \times 10^{-8} \Omega \cdot m\). The wire diameter, \(d\), is commonly specified by the American wire gauge (AWG), which is an integer, \(n\). The diameter of an AWG \(n\) wire is given by the formula

\( d = 0.127 \times 2^{\frac{36-n}{39}} \text{ mm} \)

Write a function def diameter(wireGauge) that accepts the wire gauge and returns the corresponding wire diameter. Write another function def copperWireResistance(length, wireGauge) that accepts the length and gauge of a piece of copper wire and returns the resistance of that wire. The resistivity of aluminum is \(2.82 \times 10^{-8} \Omega \cdot m\). Write a third function def aluminumWireResistance(length, wireGauge) that accepts the length and gauge of a piece of aluminum wire and returns the resistance of that wire. Write a program to test these functions.

## Science P5.36

The drag force on a car is given by

\( F_D = \frac{1}{2} \rho v^2 A C_D \)

where \(\rho\) is the density of air (1.23 kg/m\(^3\)), \(v\) is the velocity in units of m/s, \(A\) is the projected area of the car (2.5 m\(^2\)), and \(C_D\) is the drag coefficient (0.2).
The amount of power in watts required to overcome such drag force is \(P = F_D v\), and the equivalent horsepower required is Hp = P/746. Write a program that accepts a car's velocity and computes the power in watts and in horsepower needed to overcome the resulting drag force. Note: 1 mph = 0.447 m/s.

## ANSWERS TO SELF-CHECK QUESTIONS

- 1. The arguments are 3.14159 and 2. The return value is 3.14.
- 2. round(4.50, 0) = 5
- 3. 3.0
- 4. Users of the function can treat it as a black box.
- 5. 27
- 6. 8 x 8 x 8 = 512
- 7. volume = sideLength * sideLength * sideLength
     return volume
- 8. def squareArea(sideLength):
        area = sideLength ** 2
        return area
- 9. (2 + 3) / (3 - 2) = 5
- 10. When the mystery function is called, x is set to 5, y is set to 7, and z becomes 12.0. Then z is changed to 6.0, and that value is returned and printed.
- 11. When the mystery function is called, x is set to 5. Then y is set to 25, and that value is returned and printed.
- 12. When the mystery function is called, n is set to 5. Then n is incremented twice, setting it to 7. That value is returned and printed.
- 13. It acts the same way: if sideLength is 0, it returns 0 directly instead of computing 0 x 0 x 0.
- 14. It returns True if n is even; False if n is odd.
- 15. def mystery(n):
        return n % 2 == 0
- 16. boxString("Hello")
    boxString("World")
- 17. The boxString function does not return a useful value. Therefore, you should not use it in a call to the print function. (The special value None will get printed in addition to the printout generated by the function.)

- 18. def shout(message):
        print(message + "!!!")
- 19. def boxString(contents):
        n = len(contents)
        print("*" * (n + 4))
        print("* " + contents + " *")
        print("*" * (n + 4))
- 20. totalPennies = getPennies(total)
    taxPennies = getPennies(total * taxRate)
    where the function is defined as
    ##
    # @param amount an amount in dollars and cents
    # @return the number of pennies in the amount
    ##
    def getPennies(amount):
        return round(100 * amount) % 100
- 21. if isEven(page) . . .
    where the function is defined as follows:
    def isEven(n):
        return n % 2 == 0
- 22. Add parameter variables so you can pass the initial balance and interest rate to the function:
    def balance(initialBalance, rate, years):
        return (initialBalance *
                (1 + rate / 100) ** years)
- 23. spaces = countSpaces(userInput)
    where the function is defined as follows:
    ##
    # @param string any string
    # @return the number of spaces in string
    ##
    def countSpaces(string):
        count = 0
        for char in string:
            if char == " ":
                count = count + 1
        return count
