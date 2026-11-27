
![](img/b30cee89e6bb5e1b38816376a8ca7aa5_411_0.png)

FIGURE 12.45 Results tab with controls and associated names.

to a list of selectable options. Because these are related to their corresponding dimensionless drag coefficients, Cd, we create a table on a separate worksheet of the workbook. It is not necessary to use a separate worksheet, but it is convenient from an organizational perspective. Figure 12.46 shows this worksheet. The worksheet tab (and worksheet itself) is named Proj Type, and the table has two named ranges. The shape range contains just the projectile types, and the shapeCd range includes the types and the drag coefficient values. We will use the latter in a table lookup.

With a shape table in place on the Proj Type worksheet, we can adjust the Properties window of the ListBox by entering “shape” for the RowSource property. When the userform is displayed, it will then present the list with the up-down

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_411_1.png)

FIGURE 12.46 New worksheet named Proj Type with two named ranges, shape and shapeCd.

arrows for the user to select. We can enter an event handler that responds to a selection in the ListBox as

```
Private Sub ShapeType_Click()
Cdrag = Application.WorksheetFunction.VLookup( _
    ShapeType.Value, Range("shapeCd"), 2, False)
Cd = Cdrag
End Sub
```

This acquires a value of the drag coefficient for the selected type, ShapeType.Value, and assigns it to the Cdrag textbox on the userform. Also, it sets the value of the Cd variable for later use in calculations. The Cd variable is declared Public in the module to make it available elsewhere.

We now move on to the main event handler that occurs when the Solve Model button on the Results tab is clicked. This requires the coding of the solution of the four differential equations modeling the trajectory. The first part of handler obtains the key data from the userforms and assigns these to variables for later use. There are checks on the validity of the entries. This is the leading code and is similar to previous applications. If there is an invalid entry, an error is displayed in a message box and the Sub is exited. The user can then click OK on the message box and return to the userform to enter a correct value. In each case, a positive entry is required so, if an entry is not made, which is equivalent to entering a zero, it is flagged as an error.

```
Private Sub SolveModel_Click()
Dim m, a, x0, y0, thetad, theta, v0, Pi
Dim TravTime, TravRange
Pi = 4 * Atn(1)
m = Val(Mass)
If m < 0 Then
    MsgBox "Mass must be > 0"
    Exit Sub
End If
If lb Then
    m = m * 0.45359
End If
a = Val(Area)
If a < 0 Then
    MsgBox "Area must be > 0"
    Exit Sub
End If
If sqft Then
    a = a * 0.0929
End If
x0 = Val(x0Str)
If x0ft Then
    x0 = x0 * 0.3048
End If
y0 = Val(y0Str)
If y0 < 0 Then
    MsgBox "y0 must be >= 0"
    Exit Sub
End If
If y0ft Then
    y0 = y0 * 0.3048
End If
thetad = Val(thetastr)
If thetad <= 0 Or thetad > 75 Then
    MsgBox "Theta must be > 0 and <= 75 degrees"
    Exit Sub
End If
theta = thetad / 180 * Pi
v0 = Val(v0Str)
If v0 < 0 Then
    MsgBox "v0 must be > 0"
    Exit Sub
End If
If ftpers Then
    v0 = v0 * 0.3048
End If
```

The calculations that follow consist primarily of solving the differential equations. Here, we make the choice of placing that in the module and using a Sub Call from the event handler. This, including the final statements of the event handler, is

```
Call SolvMod1(m, a, x0, y0, theta, v0, TravTime, TravRange)
travTimeStr = FormatNumber(TravTime, 2)
If ftRange Then
    TravRange = TravRange / 0.3048
End If
RangeStr = FormatNumber(TravRange, 2)
End Sub
```

The arguments to the SolvMod1 Sub include all the input variables required to solve the equations and two additional arguments, TravTime and TravRange, which are the results returned for display on the userform. The final statements use these two arguments, checking for units for the display of the range. Note that the variables Cd and rho are declared Public in the module and therefore will be available there for the calculations.

We consider the SolvMod1 Sub in the module next. This involves developing a strategy for solving the differential equations. The independent variable is time. We would like to solve the equations to a final time that allows the trajectory elevation, y, to reach zero where the projectile has encountered the ground. A dilemma is that, for each set of parameters, this will be a different time. If we use the Euler method to solve the equations (as shown in Chapter 7), we need to use a step size sufficiently small to provide an acceptable solution.

The strategy we adopt is to use Equation 12.1, describing a projectile with no air resistance, to solve for the range distance, x_max, at which y = 0. Given that value and the component of the launch velocity in the x direction, we can calculate a t_max value. Once we include air resistance and solve the differential equations, we know that the actual time and distance at which the projectile returns to ground will be less than that predicted based on Equation 12.1, but those predictions will provide a practical limit to which we can solve the equations. Equation 12.1 is a quadratic polynomial, so, for y = 0, we can write it as

y = 0 = \tan(\theta)x_{max} - \frac{g}{2v_0^2 \cos^2(\theta)}x_{max}^2 + y_0

or, in traditional format,

-\frac{g}{2v_0^2 \cos^2(\theta)}x_{max}^2 + \tan(\theta)x_{max} + y_0 = 0 \Leftrightarrow ax_{max}^2 + bx_{max} + c = 0

where the solution is well known as

x_{max} = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} \quad \text{where} \quad a = -\frac{g}{2v_0^2 \cos^2(\theta)} \quad b = \tan(\theta) \quad c = y_0

where the correct result for the \pm is the minus sign, -

The initial statements of the event handler are:

```
Sub SolvMod1(m, Ar, x0, y0, theta, v0, TravTime, TravRange)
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

Then, the step size for the solution is computed to allow for 1,000 steps. Thus, we have now defined the extent of the Euler method solution of the differential equations. Based on Equations 12.2 through 12.5, the following code generates that solution

```
'solve 4 ode's using the Euler method
'establish initial conditions, i = 0
vy0 = v0 * Sin(theta)
tm(0) = 0
x(0) = x0
y(0) = y0
vx(0) = vx0
vy(0) = vy0
For i = 0 To 999
    'compute derivatives
    dx(i) = vx(i)
    dy(i) = vy(i)
    dvx(i) = -cdd * vx(i) / 2 / m * Sqr(vx(i) ^ 2 + vy(i) ^ 2)
    dvy(i) = -g - cdd * vy(i) / 2 / m * Sqr(vx(i) ^ 2 + vy(i) ^ 2)
    'integrate
    tm(i + 1) = tm(i) + dt
    x(i + 1) = x(i) + dx(i) * dt
    y(i + 1) = y(i) + dy(i) * dt
    vx(i + 1) = vx(i) + dvx(i) * dt
    vy(i + 1) = vy(i) + dvy(i) * dt
Next i
```

The solution populates the arrays declared in the Dim statements. You will note that we have not used the option Base 1 declaration here. We find it convenient to use the 0 index for the initial condition and then 1,000 steps forward from there. The For loop only iterates to i = 999 because the last iteration computes the solution for the index i + 1 = 1,000.

When the solution is complete, it includes time values out to tmax, which will include y values that go below zero because of the manner that tmax was determined based on the no-friction model. We need to determine where the y values go negative. The following code steps back from the end of the y array to determine the index where that happens. This will provide the last positive y value before it goes negative, and, given the small step size, it will be close enough to the ground for a well-described plot of the trajectory.

```
'find travel time and range
'step back from end of solution
'until y >= 0
For i = 1000 To 0 Step -1
    If y(i) >= 0 Then Exit For
Next i
imax = i
```
