Once the liquid in the tank reaches the highest level, it begins to spill over and the rate into the tank is the same as the rate out of the tank and the level no longer changes. This system will be at steady state as long as nothing changes, and, perhaps, having negative consequences for the surroundings.

# Time dependent flows

To this point we have considered all the inlet flows to be constants. We should now consider what happens when they are functions of time. When we specify the flow rate as a function of time we have said nothing about the mechanism that gives rise to the observed functionality. It is simply a statement based on observation. There are cases in which the consideration of the mechanism can make it plain that flows will be time dependent. For example the pumping of our hearts is periodic and gives rise to periodic, or pulsating flow of blood. As we open a valve or faucet, the flow grows in relation to the rate at which we open it and the opposite happens when we are closing the valve. There are other cases in which the flow may be periodic, pulsating, or otherwise time dependent.

An interesting case to begin examine is the periodic flow into a tank. We have already analyzed this for constant flow, but what would be different about for example a periodic flow? How would this affect the time dependence of the rate of mass accumulation in the tank? To begin let's consider a continuous, periodic flow with a sinusoidal dependence upon time. The flow rate could be described as:

```
qf [ t ] = qf0 ( 1 + α Sin [ β t ] )
```

where qf0 is a constant flow rate that is modulated by a sine wave, where α and β are constants and t has the usual meaning of time. The constant α is dimensionless, whereas the constant β has dimensions of inverse time. To see what this would look like we can plot it for some specific values of qf0, α, and β.

```
Remove[qf, α, β, t]
qf[t_]:=qf0(1 + αSin[βt])
qf0 = 10;
α = 0.5;
β = 0.25;
Plot[{qf[t], qf0}, {t, 0, 100}, PlotStyle → {Hue[0.1], Hue[0]},
AxesLabel → {"t, min", "qf[t], L/min"}, PlotRange → {{0, 16}}]
```