The approach in the foregoing example can be employed to develop an algorithm for the parachutist problem. Recall that, given an initial condition for time and velocity, the problem involved iteratively solving the formula

```
v_{i+1} = v_i + \frac{dv_i}{dt} \Delta t \tag{2.1}
```

Now also remember that if we desired to attain good accuracy, we would need to employ small steps. Therefore, we would probably want to apply the formula repeatedly from the initial time to the final time. Consequently, an algorithm to solve the problem would be based on a loop.

For example, suppose that we started the computation at t = 0 and wanted to predict the velocity at t = 4 s using a time step of Δt = 0.5 s. We would, therefore, need to apply Eq. (2.1) eight times, that is,

```
n = \frac{4}{0.5} = 8
```

where n = the number of iterations of the loop. Because this result is exact, that is, the ratio is an integer, we can use a count-controlled loop as the basis for the algorithm. Here is an example of the pseudocode:

```
g = 9.8
INPUT cd, m
INPUT ti, vi, tf, dt
t = ti
v = vi
n = (tf - ti) / dt
DOFOR i = 1 TO n
  dvdt = g - (cd / m) * v
  v = v + dvdt * dt
  t = t + dt
ENDDO
DISPLAY v
```

Although this scheme is simple to program, it is not foolproof. In particular, it will work only if the computation interval is evenly divisible by the time step.² In order to cover such cases, a decision loop can be substituted in place of the shaded area in the previous pseudocode. The final result is

```
g = 9.8
INPUT cd, m
INPUT ti, vi, tf, dt
t = ti
v = vi
```

²This problem is compounded by the fact that computers use base-2 number representation for their internal math. Consequently, some apparently evenly divisible numbers do not yield integers when the division is implemented on a computer. We will cover this in Chap. 3.