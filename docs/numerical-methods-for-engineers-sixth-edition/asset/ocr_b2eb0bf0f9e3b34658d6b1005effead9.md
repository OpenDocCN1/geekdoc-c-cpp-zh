# 27.1.1 The Shooting Method

The shooting method is based on converting the boundary-value problem into an equivalent initial-value problem. A trial-and-error approach is then implemented to solve the initial value version. The approach can be illustrated by an example.

# EXAMPLE 27.1

# The Shooting Method

Problem Statement. Use the shooting method to solve Eq. (27.1) for a 10-m rod with h' = 0.01 m^2, Ta = 20, and the boundary conditions

T(0) = 40   T(10) = 200

Solution. Using the same approach as was employed to transform Eq. (PT7.2) into Eqs. (PT7.3) through (PT7.6), the second-order equation can be expressed as two first-order ODEs:

dT/dx = z (E27.1.1)
dz/dx = h'(T - Ta) (E27.1.2)

To solve these equations, we require an initial value for z. For the shooting method, we guess a value—say, z(0) = 10. The solution is then obtained by integrating Eq. (E27.1.1) and (E27.1.2) simultaneously. For example, using a fourth-order RK method with a step size of 2, we obtain a value at the end of the interval of T(10) = 168.3797 (Fig. 27.3a), which differs from the boundary condition of T(10) = 200. Therefore, we make another guess, z(0) = 20, and perform the computation again. This time, the result of T(10) = 285.8980 is obtained (Fig. 27.3b).

Now, because the original ODE is linear, the values

z(0) = 10   T(10) = 168.3797

and

z(0) = 20   T(10) = 285.8980

are linearly related. As such, they can be used to compute the value of z(0) that yields T(10) = 200. A linear interpolation formula [recall Eq. (18.2)] can be employed for this purpose:

z(0) = 10 + (20 - 10)/(285.8980 - 168.3797)(200 - 168.3797) = 12.6907

This value can then be used to determine the correct solution, as depicted in Fig. 27.3c.