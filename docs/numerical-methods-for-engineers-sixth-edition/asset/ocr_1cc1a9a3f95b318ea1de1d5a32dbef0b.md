# TABLE 24.5 Results of using various-point Gauss quadrature formulas to approximate the integral.

| Points | Estimate | $\epsilon_r$ (%) |
|---|---|---|
| 2 | 11.9978243 | 22.1 |
| 3 | 15.6575502 | -1.59 |
| 4 | 15.4058023 | $4.42 \times 10^{-2}$ |
| 5 | 15.4126391 | $-2.01 \times 10^{-4}$ |
| 6 | 15.4126109 | $-1.82 \times 10^{-5}$ |

The integral estimate of 15.41261 can be substituted into Eq. (24.12) to compute an $I_{rms}$ of 3.925890 A. This result could then be employed to guide other aspects of the design and operation of the circuit.

# 24.4 NUMERICAL INTEGRATION TO COMPUTE WORK (MECHANICAL/AEROSPACE ENGINEERING)

Background. Many engineering problems involve the calculation of work. The general formula is

Work = force $\times$ distance

When you were introduced to this concept in high school physics, simple applications were presented using forces that remained constant throughout the displacement. For example, if a force of 10 lb was used to pull a block a distance of 15 ft, the work would be calculated as 150 ft $\cdot$ lb.

Although such a simple computation is useful for introducing the concept, realistic problem settings are usually more complex. For example, suppose that the force varies during the course of the calculation. In such cases, the work equation is reexpressed as

$W = \int_{x_0}^{x_n} F(x) \, dx$ (24.14)

where $W = \text{work (ft} \cdot \text{lb)}$, $x_0$ and $x_n = \text{the initial and final positions, respectively, and } F(x) = \text{a force that varies as a function of position. If } F(x) \text{ is easy to integrate, Eq. (24.14) can be evaluated analytically. However, in a realistic problem setting, the force might not be expressed in such a manner. In fact, when analyzing measured data, the force might be available only in tabular form. For such cases, numerical integration is the only viable option for the evaluation.

Further complexity is introduced if the angle between the force and the direction of movement also varies as a function of position (Fig. 24.5). The work equation can be modified further to account for this effect, as in

$W = \int_{x_0}^{x_n} F(x) \cos[\theta(x)] \, dx$ (24.15)

Again, if $F(x)$ and $\theta(x)$ are simple functions, Eq. (24.15) might be solved analytically. However, as in Fig. 24.5, it is more likely that the functional relationship is complicated. For this situation, numerical methods provide the only alternative for determining the integral.