a function that relates the flow rate out of the tank to the level in the tank. The parameter value that fitted the data includes within it the cross section area of the tank, as you may recall from the original statement:

\frac{dh[t]}{dt} = -\frac{f[h[t]]}{A} = -\frac{q[h[t]]}{A} = \\
-k\sqrt{h[t]} = -\frac{m}{A}\sqrt{h[t]} \\
\Rightarrow k = \frac{m}{A} = 0.10

At this point we should analyze the dimensions of the parameter on the right-hand side. The left-hand side has dimensions of length time$^{-1}$, so too must the right-hand side. Therefore we can solve for the dimensions on the parameter m:

```
Solve[\frac{\text{Length}}{\text{time}} == \frac{m}{\text{Length}^2 \sqrt{\text{Length}, m}}]
```

\left\{\left\{m \rightarrow \frac{\text{Length}^{5/2}}{\text{time}}\right\}\right\}

Now if we rerun the experiment we just described, but vary the orifice area, then we will find that the rate of flow increases in proportion to the increase in the orifice area.

From experiments like these, Torricelli finally deduced that the flow rate looked like this:

q [ h ] = b A o \sqrt{h[t]}

It turns out that b1 is another constant b times the square root of 2 g where, g is the acceleration due to gravity.

q [ h ] = b A o \sqrt{2g} \sqrt{h[t]}

Thus, in full form, Torricelli's law is:

q [ h ] = b A o \sqrt{2gh[t]}

The parameter b is found empirically. It too has physical meaning; it is related to the resistance to flow through the orifice. If the orifice were perfectly smooth, then b would have a value of unity, alternatively, if the orifice has roughness that disturbs the flow then b is less than unity. It is a measure of the friction at the wall of the opening. We can check for dimensional consistency one more time and we find: