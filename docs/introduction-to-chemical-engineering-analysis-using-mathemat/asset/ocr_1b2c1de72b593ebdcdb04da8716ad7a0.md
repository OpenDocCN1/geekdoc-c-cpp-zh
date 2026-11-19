time interval:

```
$$m^{\circ}_{in} \Delta t = m^{\circ}_{out} \Delta t$$
```

Third, when the rates of mass flow in and out are multiplied by time, the result is the total mass that flowed in and the total mass that flowed out and these are equal quantities.

```
$$m_{in} = m_{out}$$
```

The last equation is very simple and yet it is very powerful, and it is referred to as the steady state mass (or material) balance. It can also be thought of as the integral mass balance. The word balance appears because the mass is in balanced by the mass out at steady state.

Two more ideas need to be added at this point that are formalisms. First, on the left-hand side we wrote the derivative of mass with respect to time, the net mass accumulation term. Formally, for any process that is not at steady state, the left-hand side will be non-zero, and we will be solving a differential equation the solution of which will provide a time dependent function, either m [ t ] or some other function of time that is a measurable directly related to the time dependent mass function. Therefore, we will write m [ t ] instead of just m in the derivative. Second, recall that when we wrote the differential mass balance, on the right-hand side we placed these two terms for the mass flows, $m^{\circ}_{in}$ and $m^{\circ}_{out}$, on the right-hand side. To be clear these represent the sum of all flows. Which is to say there may be many different flows and in many different flows out, and we can account for all of them formally with this equation. Putting these two together we rewrite the differential mass balance with mass as a function of time and with the sum of all flows in and out shown explicitly, and likewise for the integral mass balance:

```
$$\frac{dm[t]}{dt} = \sum_{i=1}^x m^{\circ}_{in,i} - \sum_{j=1}^y m^{\circ}_{out,j}$$ 

 $$0 = \left( \sum_{i=1}^x m^{\circ}_{in,i} - \sum_{j=1}^y m^{\circ}_{out,j} \right) \Delta t$$
```

The differential and integral mass balance equations are the key unifying principles that we will use throughout this book. These will be all we need in order to analyze and model a wide array of elementary single and multicomponent systems, with and without reaction and across phases, and whether they change in time or stay the same. This is the foundation upon which everything else we do will be built. The best way to illustrate how to use this mathematical statement of conservation of mass is through examples.