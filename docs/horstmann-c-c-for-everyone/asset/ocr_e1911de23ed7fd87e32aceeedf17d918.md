```
private:
    ...
};
```

# Engineering P9.24

Implement a class Car with the following properties. A car has a certain fuel efficiency (measured in miles/gallon) and a certain amount of fuel in the gas tank. The efficiency is specified in the constructor, and the initial fuel level is 0. Supply a member function drive that simulates driving the car for a certain distance, reducing the fuel level in the gas tank, and member functions get_gas_level, to return the current fuel level, and add_gas, to tank up. Sample usage:

```
Car my_hybrid(50); // 50 miles per gallon
my_hybrid.add_gas(20); // Tank 20 gallons
my_hybrid.drive(100); // Drive 100 miles
cout << my_hybrid.get_gas_level() << endl; // Print fuel remaining
```

# Engineering P9.25

Write a program that prints all real solutions to the quadratic equation ax^2 + bx + c = 0. Read in a, b, c and use the quadratic formula. You may assume that a != 0. If the discriminant b^2 - 4ac is negative, display a message stating that there are no real solutions.

Implement a class QuadraticEquation whose constructor receives the coefficients a, b, c of the quadratic equation. Supply member functions get_solution1 and get_solution2 that get the solutions, using the quadratic formula, or 0 if no solution exists. The get_solution1 function should return the smaller of the two solutions.

Supply a function bool has_solutions() const that returns false if the discriminant is negative.

# Engineering P9.26

Design a class Cannonball to model a cannonball that is fired into the air. A ball has

+   - An x- and a y-position.
+   - An x- and a y-velocity.

Supply the following member functions:

+   - A constructor with an x-position (the y-position is initially 0)
+   - A member function move(double sec) that moves the ball to the next position (First compute the distance traveled in sec seconds, using the current velocities, then update the x- and y-positions; then update the y-velocity by taking into account the gravitational acceleration of -9.81 m/sec^2; the x-velocity is unchanged.) (See Exercise P4.29 for additional details.)
+   - A member function shoot whose parameters are the angle alpha and initial velocity v. (Compute the x-velocity as v cos alpha and the y-velocity as v sin alpha; then keep calling move with a time interval of 0.1 seconds until the y-position is <= 0; display the (x, y) position after every move.)

Use this class in a program that prompts the user for the starting angle and the initial velocity. Then call shoot.

# Engineering P9.27

The colored bands on the top-most resistor shown in the photo below indicate a resistance of 6.2 kΩ ±5%. The resistor tolerance of ±5% indicates the acceptable variation in the resistance. A 6.2 kΩ ±5% resistor could have a resistance as small as 5.89 kΩ or as large as 6.51 kΩ. We say that 6.2 kΩ is the nominal value of the resistance and that the actual value of the resistance can be any value between 5.89 kΩ and 6.51 kΩ.