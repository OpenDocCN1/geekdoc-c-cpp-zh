Now, we can get quite a general non-dimensionalized solution for this case, which can be used for specific cases simply by computing the time constants from the parameters. Let's take this step by step. Firstly, we need to make the equations appear simpler and without all the subscripts, all of which are essential to doing the analysis, but are cumbersome when we write the code to solve the equations. Let the following new function names be defined:

$X_{i,h,c} = y[\theta]$
$X_{i,s,c} = z[\theta]$
\(\frac{dX_{i,h,c}}{d\theta} = (1 - X_{i,h,c} \cdot \frac{\theta_{hc}}{\tau_{hc}} [X_{i,h,c} - K_d X_{i,s,c}] ==\)
\(y'[\theta]==(1 - y[\theta]) - \frac{\theta_{hc}}{\tau_{hc}} (y[\theta] - Kd * z[\theta])\)
\(\frac{dXisc}{d\theta} = (X_{i,s,f} - X_{i,s,c}) + \frac{\theta_{hc}}{\tau_{sc}} [X_{i,h,c} - K_d X_{i,s,c}] ==\)
\(z'[\theta]==(zf - z[\theta]) + \frac{\theta_{hc}}{\tau_{sc}} (y[\theta] - Kd * z[\theta])\)

The equations for y'[θ] and z'[θ] become the equations we need to solve in θ for a given set of initial conditions. The initial concentrations of product i in the heavy and the light phases within unit 1 (not the feed streams) are what we specify as the initial conditions. These are the initial conditions within the control volume, which in this case is the whole of the liquid volume in Unit 1. Rather than using specific numerical values for these two conditions, we will let them be parameters that can be set to different values i.e. y[0]==yo, z[0]==zo.

The code for solving these analytically is shown below. We begin by clearing all the variable and parameters. Then we use DSolve to find the theta-dependent solutions. Remember theta, θ, is the reduced time, the ratio of real time to the holding time of the heavy phase in Unit 1. We should have solutions for both y [ θ ] and z [ θ ] and we name the solution set "sol". Let's see what we get:

```
Clear[Kd, zf, yo, theta, rhc, zo, y, z]
sol =
DSolve[
{y'[θ]==(1 - y[θ]) - (y[θ] - Kd * z[θ]),
z'[θ]==(zf - z[θ]) + (y[θ] - Kd * z[θ]),
y[0] == yo, z[0] == zo),
```