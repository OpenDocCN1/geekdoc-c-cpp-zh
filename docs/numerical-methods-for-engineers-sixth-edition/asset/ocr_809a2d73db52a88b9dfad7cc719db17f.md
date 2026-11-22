![](bbox=[0.42, 0.06, 0.79, 0.36])

FIGURE PT6.2 Graphical representation of the integral of f(x) between the limits x = a to b. The integral is equivalent to the area under the curve.

As outlined above, the “marking off” or “discrimination” of differentiation and the “bringing together” of integration are closely linked processes that are, in fact, inversely related (Fig. PT6.3). For example, if we are given a function y(t) that specifies an object’s position as a function of time, differentiation provides a means to determine its velocity, as in (Fig. PT6.3a).

```
v(t) = \frac{d}{dt}y(t)
```

Conversely, if we are provided with velocity as a function of time, integration can be used to determine its position (Fig. PT6.3b),

```
y(t) = \int_0^t v(t) dt
```

Thus, we can make the general claim that the evaluation of the integral

```
I = \int_a^b f(x) dx
```

is equivalent to solving the differential equation

```
\frac{dy}{dx} = f(x)
```

for y(x) given the initial condition y(a) = 0.

Because of this close relationship, we have opted to devote this part of the book to both processes. Among other things, this will provide the opportunity to highlight their