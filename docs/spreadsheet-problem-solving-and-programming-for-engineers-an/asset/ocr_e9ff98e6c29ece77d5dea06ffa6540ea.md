There are many numerical methods for accomplishing quadrature (see Chapra and Canale 2020). However, the trapezoidal rule has the advantage that it is simple to implement on the spreadsheet and, with intervals small enough, it provides a reasonably accurate result.

# 7.5.2 SOLVING INITIAL-VALUE ORDINARY DIFFERENTIAL EQUATIONS

The primary difference between the two Equations 7.13 and 7.14 is for the first, f_i(t) is known a priori for any domain of the independent variable, t. That is not the case for f_i(y) because it depends on the current value of the dependent variable, y. Figure 7.31 depicts the initial situation for approximate solution of an initial-value ordinary differential equation. We know the initial values of the independent and dependent variables and can then evaluate the initial rate of change from the differential equation.

The question is how to proceed from the situation in Figure 7.31 to evolve the approximate solution of the differential equation. The Euler method, which is the simplest approach, is well suited to implementation on a spreadsheet, and, for many real problems, is adequate. Figure 7.32 illustrates the basis of the Euler method.

From the initial scenario in Figure 7.31, a straight line based on the original derivative value is projected out to t_1, using a small time interval Δt, and the dependent variable at that point becomes the approximation to the solution, as

![](bbox=[0.35, 0.51, 0.65, 0.67])

FIGURE 7.31 Initial scenario for solving a differential equation.

![](bbox=[0.35, 0.73, 0.65, 0.89])

FIGURE 7.32 Illustration of the first two steps of the Euler method.