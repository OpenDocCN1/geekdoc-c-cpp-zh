limitation in the parallel and distributed systems that are described in Chapters 2 and 3 of this book.

# ## 6.1 CHARACTERISATION

Recent advances in integrated circuit design, in particular the levels of integration now possible, will allow many new architectural ideas to be put into practice. Technology also becomes a key component in some of the parameters we have defined. In particular the specific performance of a parallel computer, defined in §13.4 as the performance per unit parallelism, will be very technology-dependent. The most obvious contribution to this will be made in terms of circuit speed. This may, in well designed systems, be measured by the propagation delay of a single logic gate, \(\tau_d\). More indirect influences will be made in terms of power dissipation, as this is a major factor in determining packing densities and levels of integration.

The power required per gate, \(P_D\), is made up from a static and transient power requirement. In the case of a 'demand' logic gate the static requirement is very small and the gate only draws power when switched. The power requirements here will therefore be a function of clocking frequency. Other logic is termed 'loss load' and here the transients are small compared with the static power requirements. In general the power requirement varies with logic output, thus average power dissipation is usually given.

In any technology there will always be some trade-off between power and gate delay, as devices will switch faster if driven harder. The operation point on this power delay curve is sometimes fixed in production, alternatively it may be varied using resistors external to the chip. The product \(\tau_d P_D\) is another parameter associated with a given technology and gives a measure of the switching energy of a gate, e.g.

```
\(E_{sw} = \tau_d P_D.\) (6.1)
```

To illustrate the importance of switching energy or power dissipation parameters, we will consider the power requirements for a single integrated circuit. In general the power limit for a single integrated circuit is around 2 W, although this may be more than doubled using bonded heat sink packaging and possibly fluid cooling. However, assuming 2 W per package, how many gates can be assembled onto a single chip? For the loss load gate this is given by equation (6.2) where \(\bar{P_D}\) is the average power dissipation per gate:

```
\(N_g \leqslant 2/\bar{P_D}.\) (6.2)
```