where m = mass of an individual parcel (kg), M_t = total load being dropped (kg), and n = total number of parcels.

Finally, the cost of each chute is related to chute size in a nonlinear fashion,

Cost per chute = c_0 + c_1 l + c_2 A^2

(PT4.4)

where c_0, c_1, and c_2 = cost coefficients. The constant term, c_0, is the base price for the chutes. The nonlinear relationship between cost and area exists because larger chutes are much more difficult to construct than small chutes.

Determine the size (r) and number of chutes (n) that result in minimum cost while at the same time meeting the requirement of having a sufficiently small impact velocity.

Solution. The objective here is to determine the number and size of parachutes to minimize the cost of the airlift. The problem is constrained because the parcels must have an impact velocity less than a critical value.

The cost can be computed by multiplying the cost of the individual parachute [Eq. (PT4.4)] by the number of parachutes (n). Thus, the function you wish to minimize, which is formally called the objective function, is written as

Minimize C = n(c_0 + c_1 l + c_2 A^2)

(PT4.5)

where C = cost ($) and A and l are calculated by Eqs. (PT4.1) and (PT4.2), respectively.

Next, we must specify the constraints. For this problem there are two constraints. First, the impact velocity must be equal to or less than the critical velocity,

v \le v_c

(PT4.6)

Second, the number of parcels must be an integer and greater than or equal to 1,

n \ge 1

(PT4.7)

where n is an integer.

At this point, the optimization problem has been formulated. As can be seen, it is a nonlinear constrained problem.

Although the problem has been broadly formulated, one more issue must be addressed: How do we determine the impact velocity v? Recall from Chap. 1 that the velocity of a falling object can be computed with

v = \frac{gm}{c}(1 - e^{-(c/m)t})

(1.10)

where v = velocity (m/s), g = acceleration of gravity (m/s^2), m = mass (kg), and t = time (s).

Although Eq. (1.10) provides a relationship between v and t, we need to know how long the mass falls. Therefore, we need a relationship between the drop distance z and the time of fall t. The drop distance can be calculated from the velocity in Eq. (1.10) by integration

z = \int_0^t \frac{gm}{c}(1 - e^{-(c/m)t}) dt

(PT4.8)

This integral can be evaluated to yield

z = z_0 - \frac{gm}{c}t + \frac{gm^2}{c^2}(1 - e^{-(c/m)t})

(PT4.9)