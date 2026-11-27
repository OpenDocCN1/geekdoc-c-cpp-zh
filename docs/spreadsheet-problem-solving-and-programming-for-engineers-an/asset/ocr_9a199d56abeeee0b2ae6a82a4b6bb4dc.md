The strategy we adopt is to use Equation 12.1, describing a projectile with no air resistance, to solve for the range distance, x_max, at which y = 0. Given that value and the component of the launch velocity in the x direction, we can calculate a t_max value. Once we include air resistance and solve the differential equations, we know that the actual time and distance at which the projectile returns to ground will be less than that predicted based on Equation 12.1, but those predictions will provide a practical limit to which we can solve the equations. Equation 12.1 is a quadratic polynomial, so, for y = 0, we can write it as

y = 0 = \tan(\theta)x_{max} - \frac{g}{2v_0^2 \cos^2(\theta)}x_{max}^2 + y_0

or, in traditional format,

-\frac{g}{2v_0^2 \cos^2(\theta)}x_{max}^2 + \tan(\theta)x_{max} + y_0 = 0 \Leftrightarrow ax_{max}^2 + bx_{max} + c = 0

where the solution is well known as

x_{max} = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} \quad \text{where} \quad a = -\frac{g}{2v_0^2 \cos^2(\theta)} \quad b = \tan(\theta) \quad c = y_0

where the correct result for the \pm is the minus sign, -

The initial statements of the event handler are:

```
Sub SolvModl(m, Ar, x0, y0, theta, v0, TravTime, TravRange)
Dim cdd, a, b, c, xmax, tmax, dt, vx0, vy0
Dim i As Integer, imax As Integer, j As Integer
Dim tm(1000), x(1000), y(1000), vx(1000), vy(1000)
Dim dx(1000), dy(1000), dvx(1000), dvy(1000), soln()
g = 9.81
cdd = Cd * rho * Ar
' based on no-drag, parabolic model,
' solve for x and t when y => 0
a = -g / 2 / v0 ^ 2 / Cos(theta) ^ 2
b = Tan(theta)
c = y0
xmax = (-b - Sqr(b ^ 2 - 4 * a * c)) / 2 / a
vx0 = v0 * Cos(theta)
tmax = xmax / vx0
dt = tmax / 1000
```

The Dim statements include the local variables used to determine the x_max and t_max values. There are other Dim statements for variables later in the event handler code. You can see how x_max is determined with Equation 12.14 and then t_max is determined by dividing x_max by the x component of the launch velocity, v_x(0).