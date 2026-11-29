
## Constructing Maclaurin Polynomials

2021 BC 2 For time t >= 0 a particle P moves in the xy-plane with position (x1(t), y1(t)) and velocity vector [(t-1) * e^(t^2), sin(t^(1.25))]. At time t = 0 the particle's position is (-2,5).

- a) Find the particle's speed at time t=1.2. Find the acceleration vector of the particle at time t=1.2.

To solve the problem above, set the calculator's mode to parametric from function and return to the y=. Leave X1 and Y1 for position functions and use X2 and Y2 for velocity components.

For X2T, enter the given X component of the velocity that was given in the problem, which is the quantity of (T-1)*e^(T^2). Next, turn to the Y coordinate of the velocity: sin(T^1.25). Once you have entered the Y component of the velocity, move to answer the questions posed in part A of the problem.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_44_0.png)

In the problem, the first question thrown was what the speed of the particle is at time equals 1.2. First, you would need to find the length of the velocity vector, which would be the square root of the sum of the squares of its components, evaluated at 1.2. In the parametric, hit X2T – retrieve X2T, evaluated at 1.2 and raised to the second power. Next, retrieve Y2T – the Y component of the velocity – and evaluate it at 1.2 and square the value. The result gives the speed or magnitude of the velocity of 1.271488247 as equated below.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_45_0.png)

The problem also wants you to identify the acceleration vector. Similar to the velocity vector, you are going to provide the acceleration vector in two components. To do this, use X3 and Y3 to take the derivatives of the X and Y components of the velocity vector. Pull up the derivative from the math venue – derivative with respect to T. Next, retrieve X2T and it will give you the derivative function for the acceleration. In the same vein, do this for the Y component (the Y component of the acceleration will be the derivative of the Y component of the velocity). Retrieve Y2T and differentiate with respect to T.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_45_1.png)

When you return to the calculator screen, evaluate those two components that were just defined at 1.2 to answer that question about acceleration. X3T evaluated at 1.2 will give you the X component of the acceleration. From the parametric Y variables menu, retrieve Y3T and evaluate it at 1.2, which will give you the Y component of your acceleration.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_46_0.png)

- Part B of the problem queries the total distance traveled by the particle over the time interval 0 to 1.2. To solve this, you will need an integral. Pull up the fnInt( - which gives a nice integral template - by pressing the math key and then selecting the option. Integrate from 0 to 1.2, and a speed function which would be the speed value from up top by copying and pasting. Edit this and enter a general speed function as your integrand by replacing the 1.2 – the specific value used in the initial part – with T. Once you have integrated with respect to T over the interval from 0 to 1.2, press enter. You will get a value that represents the total distance traveled by the particle over that time interval.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_46_1.png)

- In Part C of the problem, you are asked to find the coordinates of the point which particle is farthest to the left and why there is no such point where it is furthest to the right. Since you have gotten that position of (-2, 5) and a velocity vector, you are going to use that to create position functions for this particle.

Go to the y= menu, and fill the X1T and Y1T positions. For X1T enter the initial coordinate at time 0, which is negative 2 and add on an integral that will represent the change in the x-coordinate – over the time interval from 0 to T. Integrate from 0 to T the X component of the velocity. To do this, you will need to go to the Y variables to pick off the parametric X component of velocity, which is X2. Next, integrate that with respect to T. This will give you the x-coordinate of your position at time T.

For the y-coordinate, you will need the initial y-coordinate at time 0 which is 5. Add on the net change in the y-coordinate of the position by integrating the y-coordinate of the velocity, over the time interval from 0 to T. Next, retrieve Y2T from your parametric variables menu, and integrate with respect to T. This will give you the coordinate position functions for your particle.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_47_0.png)

The next step is to turn off or deselect X2 Y2 X3T because you are required to graph the position of the particle. Starting at time Tmin=0, go ahead and graph to Tmax=2. Once this is done, you will get your particle. When you hit trace, the cursor will move along, visualizing the motion of the particle.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_48_0.png)

Go back to the y= menu and review the velocity function. Considering left and right (the x-coordinate), you will notice that you got the factor of T-1 and a factor of e^(T^2). T-1 will be negative when T has a value of less than one and it will be positive when T has a value greater than one. The e^(T^2) will always be positive. This means that the x-coordinate or X component of velocity is exactly 0 at 1, and that will represent the leftmost point of the position of your particle. Evaluate X1T at 1 to get the x-coordinate of the position and retrieve the y-coordinate. Once you calculate Y1T at 1, you will have the coordinates of the leftmost position.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_48_1.png)

## Analyzing Functions Using Graphical Information

To begin, go to the stat editor by pressing the stat button, and this will put the calculator in a spreadsheet-like environment, which displays the lists. In the built-in list, hit insert on the L1 editor, and name your list. The tabular data that is presented has some time data and corresponding values of the derivative of y, where y is the vertical position of a particle moving.

Name the first list time and go ahead to enter the time data (0, 2, 6, 8, 10, & 12). Next, go back up into the header (up to L1) and hit insert again. Enter the corresponding values of y prime (the derivative of y). Name the list (YDER as shown in the example) for y derivative, and press enter. Enter the corresponding y prime values for the YDER list.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_49_0.png)

Next, plot the derivatives as points. Use the stat plot > plot 1, turn it on for graphing and plot the points. For the X list, enter for TIME and enter YDER for the Y list. To mark the points, leave it as a simple dot. Once this is done, you will get the plot in ordered pairs of times and y derivative values. If you turn trace, you can trace the values.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_50_0.png)

For example, to get the approximation for the acceleration at t=4, do an average rate of change between TIME=2 and TIME=6. Go to the draw menu and pull up a line. Next, enter in the two ordered pairs (2, 8; 6, -2), over the interval that you will use to approximate the acceleration at TIME=4. This draws a line segment, which allows you to determine the slope. Note that the ordered pairs are in the order x1, y1, x2, y2. This equation demands that you do y2-y1 (-2-8) divided by x2-x1 (6-2), and press enter to run the calculation. The result give you -2.5.

![](img/ccb16c155c6eaab44a8fa1b2f7d66d19_50_1.png)

Next, calculate the average acceleration over the entire time interval that was given. This would mean connecting the point from 0, 4 to 12, -5. If you draw the line, it connects the first data point to the last data point. This means that the average acceleration would be the slope of that line segment. In the calculator, enter -5-4 (the difference in the y derivative values) divided by 12-0, and press enter to calculate. The result gives -0.75 as the average acceleration over the entire time interval. Next, hit 2nd > prgm (draw) to
