Of particular interest will be the fixed coupon that sets the present value of a swap contract equal to zero. This is referred to as the break-even, par or fair swap rate and is the fixed coupon that swaps are traded at in practice. To calculate this fair swap rate we simply take the difference between the present value of the fixed and floating legs and set it equal to zero:

```
PV(swap) = PV(float) - PV(fixed)   (13.11)
= 0   (13.12)
```

Solving this equation leads to the following formula for the fair swap rate:

```
\hat{C} = \frac{\sum_{i=1}^N \delta_{t_i} L_{t_i} D(0, t_i)}{\sum_{i=1}^N \delta_i D(0, t_i)}   (13.13)
```

This par swap rate, \hat{C} tells us the fixed coupon at which we can enter into a swap without requiring an initial cash outlay. Clearly, examination of the formula shows that this fixed rate is a function of the expected floating rates during the contract, and we can expect a higher par swap rate as the underlying floating rates increase. It should be noted that the discount factor terms will also vary as we move the underlying discount rate process, however, they move in the same direction so this tends to be a second-order impact. As a result, we can think of the par swap rate loosely as a weighted average of the expected future floating rates.

The denominator in (13.13) is the value of a constant stream of payments and is often referred to as the annuity function:

```
A(t, T) = \sum_{i=1}^N \delta_{t_i} D(0, t_i)   (13.14)
```

This annuity function, or PV01, tells us the present value of a one basis point stream of payments between two dates and will appear repeatedly when working with swaps and options on swaps, swaptions. In fact, it can be proven that the swap rate is a martingale under the annuity numeraire. This will make the annuity measure a convention numeraire for swaption pricing and make calculation of today's annuity value a common task.

Although we choose the swap rate at trade initiation such that the present value of the contract is equal to zero, eliminating the need for an upfront exchange of capital, as interest rates move the present value of the swap will change as well. In order to measure the mark-to-market valuation of a swap, we need to reevaluate the difference in the present value of the two legs with an up to date discount rate process, as shown below:

```
V(t) = \sum_{i=1}^N \delta_{t_i} L_{t_i} D(0, t_i) - C \sum_{i=1}^N \delta_{t_i} D(0, t_i)   (13.15)
```