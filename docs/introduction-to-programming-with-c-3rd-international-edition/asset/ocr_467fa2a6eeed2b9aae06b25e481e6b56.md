+   - A no-arg constructor that creates a default account with id 0, balance 0, and annualInterestRate 0.
+   - The accessor and mutator functions for id, balance, and annualInterestRate.
+   - A function named getMonthlyInterestRate() that returns the monthly interest rate.
+   - A function named withdraw(amount) that withdraws a specified amount from the account.
+   - A function named deposit(amount) that deposits a specified amount to the account.

Draw the UML diagram for the class. Implement the class. Write a test program that creates an Account object with an account ID of 1122, a balance of 20000, and an annual interest rate of 4.5%. Use the withdraw function to withdraw $2500, use the deposit function to deposit $3000, and print the balance, the monthly interest.

# 9.4 (The MyPoint class) Design a class named MyPoint to represent a point with x- and y-coordinates. The class contains:

+   - Two data fields x and y that represent the coordinates.
+   - A no-arg constructor that creates a point (0, 0).
+   - A constructor that constructs a point with specified coordinates.
+   - Two get functions for data fields x and y, respectively.
+   - A function named distance that returns the distance from this point to another point of the MyPoint type.

Draw the UML diagram for the class. Implement the class. Write a test program that creates two points (0, 0) and (10, 30.5) and displays the distance between them.

# *9.5 (The Time class) Design a class named Time. The class contains:

+   - Data fields hour, minute, and second that represent a time.
+   - A no-arg constructor that creates a Time object for the current time.
+   - A constructor that constructs a Time object with a specified elapsed time since the midnight of Jan, 1, 1970, in seconds.
+   - A constructor that constructs a Time object with the specified hour, minute, and second.
+   - Three get functions for the data fields hour, minute, and second.
+   - A function named setTime(int elapseTime) that sets a new time for the object using the elapsed time.

Draw the UML diagram for the class. Implement the class. Write a test program that creates two Time objects, one using a no-arg constructor and the other using Time(555550), and display their hour, minute, and second.

(Hint: The first two constructors will extract hour, minute, and second from the elapsed time. For example, if the elapsed time is 555550 seconds, the hour is 10, the minute is 19, and the second is 9. For the no-arg constructor, the current time can be obtained using time(0), as shown in Listing 2.9, ShowCurrentTime.cpp.)

# *9.6 (Algebra: quadratic equations) Design a class named QuadraticEquation for a quadratic equation ax^2 + bx + c = 0. The class contains:

+   - Data fields a, b, and c that represent three coefficients.
+   - A constructor for the arguments for a, b, and c.
+   - Three get functions for a, b, and c.
+   - A function named getDiscriminant() that returns the discriminant, which is b^2 - 4ac.