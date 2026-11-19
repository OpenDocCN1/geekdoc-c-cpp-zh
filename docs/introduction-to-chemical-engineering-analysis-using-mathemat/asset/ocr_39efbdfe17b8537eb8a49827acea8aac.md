![](bbox=[0.21, 0.08, 0.74, 0.33])

![](bbox=[0.21, 0.34, 0.74, 0.6])

Starting with the first two graphs, we note that the partial pressure of gas i drops very rapidly from 1.1 atm to 1 atm. The partial pressure of the adsorbate, j, shows s-curve behavior. Early on, it exits the system with a very low pressure that begins to rise with time. When the adsorbent nears full capacity, the adsorbate “breaks through,” in the exit stream and rises in partial pressure until it matches that in the feed stream. The last two graphs are the change in concentration of the adsorbate on the adsorbent. Notice that the rise is mostly linear until the concentration approaches its limit. This is because we chose a very highly favorable equilibrium and a large rate constant for the adsorption process. While all this behavior is typical, the details are very much a result of our particular choices of parameter values.

To see how the behavior of this system changes with changes in the values of the parameters, it is useful to build a function from the code that we have produced to this point. We will choose to vary the adsorption rate constant and the maximum time and we will wrap of the