# Engineering P5.34.

In a movie theater, the angle \(\theta\) at which a viewer sees the picture on the screen depends on the distance \(x\) of the viewer from the screen. For a movie theater with the dimensions shown in the picture below, write a function that computes the angle for a given distance.

![](bbox=[0.31, 0.17, 0.8, 0.3])

Next, provide a more general function that works for theaters with arbitrary dimensions.

# Engineering P5.35.

Electric wire, like that in the photo, is a cylindrical conductor covered by an insulating material. The resistance of a piece of wire is given by the formula

![](bbox=[0.075, 0.39, 0.22, 0.545])

\(R = \frac{\rho L}{A} = \frac{4\rho L}{\pi d^2}\)

where \(\rho\) is the resistivity of the conductor, and \(L, A,\) and \(d\) are the length, cross-sectional area, and diameter of the wire. The resistivity of copper is \(1.678 \times 10^{-8} \Omega \cdot \text{m}\). The wire diameter, \(d\), is commonly specified by the American wire gauge (AWG), which is an integer, \(n\). The diameter of an AWG \(n\) wire is given by the formula

\(d = 0.127 \times 92^{\frac{36-n}{39}} \text{ mm}\)

Write a C++ function
`double diameter(int wire_gauge)`
that accepts the wire gauge and returns the corresponding wire diameter. Write another C++ function
`double copper_wire_resistance(double length, int wire_gauge)`
that accepts the length and gauge of a piece of copper wire and returns the resistance of that wire. The resistivity of aluminum is \(2.82 \times 10^{-8} \Omega \cdot \text{m}\). Write a third C++ function
`double aluminum_wire_resistance(double length, int wire_gauge)`
that accepts the length and gauge of a piece of aluminum wire and returns the resistance of that wire.
Write a C++ program to test these functions.

# Engineering P5.36.

The drag force on a car is given by

\(F_D = \frac{1}{2} \rho v^2 A C_D\)

where \(\rho\) is the density of air (\(1.23 \text{ kg/m}^3\)), \(v\) is the velocity in units of m/s, \(A\) is the projected area of the car (\(2.5 \text{ m}^2\)), and \(C_D\) is the drag coefficient (0.2).