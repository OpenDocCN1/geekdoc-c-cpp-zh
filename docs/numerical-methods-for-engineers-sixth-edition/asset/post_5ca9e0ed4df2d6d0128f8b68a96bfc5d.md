
where \( P \) is the gas pressure, \( V \) is the volume of the gas, Mwt is the molecular weight of the gas (for air, 28.97 kg/kmol), and \( R \) is the ideal gas constant (\( 8.314 \, \text{kPa m}^3/\text{kmol K} \)).

1.11 Figure P1.11 depicts the various ways in which an average man gains and loses water in one day. One liter is ingested as food, and the body metabolically produces 0.3 L. In breathing air, the exchange is 0.05 L while inhaling, and 0.4 L while exhaling over a one-day period. The body will also lose 0.2, 1.4, 0.2, and 0.35 L through sweat, urine, feces, and through the skin, respectively. In order to maintain steady-state condition, how much water must be drunk per day?

![](img/fc7b42e05f5134f23c6670046af93d32_44_0.png)

Figure P1.11

1.12 In our example of the free-falling parachutist, we assumed that the acceleration due to gravity was a constant value of \( 9.8 \, \text{m/s}^2 \). Although this is a decent approximation when we are examining falling objects near the surface of the earth, the gravitational force decreases as we move above sea level. A more general representation based on Newton’s inverse square law of gravitational attraction can be written as

\( g(x) = g(0) \frac{R^2}{(R+x)^2} \)

where \( g(x) = \) gravitational acceleration at altitude \( x \) (in m) measured upwards from the earth’s surface (\( \text{m/s}^2 \)), \( g(0) = \) gravitational acceleration at the earth’s surface (\( \cong 9.8 \, \text{m/s}^2 \)), and \( R = \) the earth’s radius (\( \cong 6.37 \times 10^6 \, \text{m} \)).

- (a) In a fashion similar to the derivation of Eq. (1.9) use a force balance to derive a differential equation for velocity as a function of time that utilizes this more complete representation of gravitation. However, for this derivation, assume that upward velocity is positive.

- (b) For the case where drag is negligible, use the chain rule to express the differential equation as a function of altitude rather than time. Recall that the chain rule is

\( \frac{dv}{dt} = \frac{dv}{dx} \frac{dx}{dt} \)

- (c) Use calculus to obtain the closed form solution where \( v = v_0 \) at \( x = 0 \).

- (d) Use Euler’s method to obtain a numerical solution from \( x = 0 \) to 100,000 m using a step of 10,000 m where the initial velocity is 1400 m/s upwards. Compute your result with the analytical solution.

1.13 Suppose that a spherical droplet of liquid evaporates at a rate that is proportional to its surface area.

\( \frac{dV}{dt} = -kA \)

where \( V = \) volume (\( \text{mm}^3 \)), \( t = \) time (min), \( k = \) the evaporation rate (\( \text{mm/min} \)), and \( A = \) surface area (\( \text{mm}^2 \)). Use Euler’s method to compute the volume of the droplet from \( t = 0 \) to 10 min using a step size of 0.25 min. Assume that \( k = 0.1 \, \text{mm/min} \) and that the droplet initially has a radius of 3 mm. Assess the validity of your results by determining the radius of your final computed volume and verifying that it is consistent with the evaporation rate.

1.14 Newton’s law of cooling says that the temperature of a body changes at a rate proportional to the difference between its temperature and that of the surrounding medium (the ambient temperature),

\( \frac{dT}{dt} = -k(T - T_a) \)

where \( T = \) the temperature of the body (\( ^\circ\text{C} \)), \( t = \) time (min), \( k = \) the proportionality constant (per min), and \( T_a = \) the ambient temperature (\( ^\circ\text{C} \)). Suppose that a cup of coffee originally has a temperature of \( 68^\circ\text{C} \). Use Euler’s method to compute the temperature from \( t = 0 \) to 10 min using a step size of 1 min if \( T_a = 21^\circ\text{C} \) and \( k = 0.1/\text{min} \).

1.15 Water accounts for roughly 60% of total body weight. Assuming it can be categorized into six regions, the percentages go as follows. Plasma claims 4.5% of the body weight and is 7.5% of the total body water. Dense connective tissue and cartilage occupies 4.5% of the total body weight and 7.5% of the total body water. Interstitial lymph is 12% of the body weight, which is 20% of the total body water. Inaccessible bone water is roughly 7.5% of the total body water and 4.5% total body weight. If intracellular water is 35% of the total body weight and transcellular water is 2.5% of the total body water, what percent of total body weight must the transcellular water be and what percent of total body water must the intracellular water be?

1.16 Cancer cells grow exponentially with a doubling time of 20 h when they have an unlimited nutrient supply. However, as the cells start to form a solid spherical tumor without a blood supply, growth at the center of the tumor becomes limited, and eventually cells start to die.

- (a) Exponential growth of cell number \( N \) can be expressed as shown, where \( \mu \) is the growth rate of the cells. For cancer cells, find the value of \( \mu \).

\(\frac{dN}{dt} = \mu N\)

- (b) Write an equation that will describe the rate of change of tumor volume during exponential growth given that the diameter of an individual cell is 20 microns.

- (c) After a particular type of tumor exceeds 500 microns in diameter, the cells at the center of the tumor die (but continue to take up space in the tumor). Determine how long it will take for the tumor to exceed this critical size.

1.17 A fluid is pumped into the network shown in Fig. P1.17. If \( Q_2 = 0.7, Q_3 = 0.5, Q_7 = 0.1, \text{and } Q_8 = 0.3 \, \text{m}^3/\text{s} \), determine the other flows.

![](img/fc7b42e05f5134f23c6670046af93d32_45_0.png)

Figure P1.17

1.18 The following information is available for a bank account:

| Date | Deposits | Withdrawals | Interest | Balance |
| :--- | :--- | :--- | :--- | :--- |
| 5/1 | | | | 1512.33 |
| 6/1 | 220.13 | 327.26 | | |
| 7/1 | 216.80 | 378.61 | | |
| 8/1 | 450.25 | 106.80 | | |
| 9/1 | 127.31 | 350.61 | | |

Note that the money earns interest which is computed as Interest = \( iB_i \) where \( i = \) the interest rate expressed as a fraction per month, and \( B_i \) the initial balance at the beginning of the month.

- (a) Use the conservation of cash to compute the balance on 6/1, 7/1, 8/1, and 9/1 if the interest rate is 1% per month \( i = 0.01/\text{month} \). Show each step in the computation.

- (b) Write a differential equation for the cash balance in the form \(\frac{dB}{dt} = f(D(t), W(t), i)\)

where \( t = \) time (months), \( D(t) = \) deposits as a function of time ($/month), \( W(t) = \) withdrawals as a function of time ($/month). For this case, assume that interest is compounded continuously; that is, interest = \( iB \).

- (c) Use Euler's method with a time step of 0.5 month to simulate the balance. Assume that the deposits and withdrawals are applied uniformly over the month.

- (d) Develop a plot of balance versus time for (a) and (c).

1.19 The velocity is equal to the rate of change of distance \( x \) (m), \(\frac{dx}{dt} = v(t)\)

- (a) Substitute Eq. (1.10) and develop an analytical solution for distance as a function of time. Assume that \( x(0) = 0 \).

- (b) Use Euler's method to numerically integrate Eqs. (P1.19) and (1.9) in order to determine both the velocity and distance fallen as a function of time for the first 10 s of free fall using the same parameters as in Example 1.2.

- (c) Develop a plot of your numerical results together with the analytical solutions.

## Programming and Software

In Chap. 1, we used a net force to develop a mathematical model to predict the fall velocity of a parachutist. This model took the form of a differential equation,

\(\frac{dv}{dt} = g - \frac{c}{m} v\)

We also learned that a solution to this equation could be obtained by a simple numerical approach called Euler's method,

\(v_{i+1} = v_i + \frac{dv_i}{dt} \Delta t\)

Given an initial condition, this equation can be implemented repeatedly to compute the velocity as a function of time. However, to obtain good accuracy, many small steps must be taken. This would be extremely laborious and time-consuming to implement by hand. However, with the aid of the computer, such calculations can be performed easily.

So our next task is to figure out how to do this. The present chapter will introduce you to how the computer is used as a tool to obtain such solutions.

### 2.1 PACKAGES AND PROGRAMMING

Today, there are two types of software users. On one hand, there are those who take what they are given. That is, they limit themselves to the capabilities found in the software's standard mode of operation. For example, it is a straightforward proposition to solve a system of linear equations or to generate a plot of x-y values with either Excel or MATLAB software. Because this usually involves a minimum of effort, most users tend to adopt this "vanilla" mode of operation. In addition, since the designers of these packages anticipate most typical user needs, many meaningful problems can be solved in this way.

But what happens when problems arise that are beyond the standard capability of the tool? Unfortunately, throwing up your hands and saying, "Sorry boss, no can do!" is not acceptable in most engineering circles. In such cases, you have two alternatives.

First, you can look for a different package and see if it is capable of solving the problem. That is one of the reasons we have chosen to cover both Excel and MATLAB in this book. As you will see, neither one is all encompassing and each has different strengths.
