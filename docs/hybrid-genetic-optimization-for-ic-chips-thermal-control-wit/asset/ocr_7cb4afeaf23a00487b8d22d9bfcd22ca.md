# Appendix D

# Sample calculation for Uncertainty in the Heat supplied to the IC chip

Q = VI

Where Q is the power input W, V is the supply voltage V, and I is the current corresponding to the supply voltage A

The uncertainty in the voltage, \(\Delta V\) is \(15 \pm 0.05\) V of the full scale

The uncertainty in the current, \(\Delta I\) is \(1 \pm 0.002\) A of the full scale

So, the uncertainty in the power input, \(\Delta Q\) is calculated using the formula given in Eqn. 9, and is given below

```
Q = \pm \sqrt{\left(\frac{\partial Q}{\partial V} \times \Delta V\right)^2 + \left(\frac{\partial Q}{\partial I} \times \Delta I\right)^2}

Q = \pm \sqrt{(I \times \Delta V)^2 + (V \times \Delta I)^2}

Q = \pm \sqrt{(1 \times 0.05)^2 + (15 \times 0.002)^2}

Q = \pm 0.0583 W
```

In term of percentage, it is

```
\frac{\Delta Q}{Q} \times 100 = \frac{\pm 0.0583}{15 \times 1} \times 100 = 0.388\%
```