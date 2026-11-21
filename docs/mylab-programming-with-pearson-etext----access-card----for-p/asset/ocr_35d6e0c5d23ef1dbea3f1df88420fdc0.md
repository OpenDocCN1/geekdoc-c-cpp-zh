15. It is important to consider the effect of thermal expansion when building a structure that must withstand changes in temperature. For example, a metal beam will expand in hot temperatures. The additional stress could cause the structure to fail. Similarly, a material will contract in cold temperatures. The linear change in length of a material if it is allowed to freely expand is described by the following equation:

$L_a = \alpha L_0 T_a$

Here, $L_a$ is the initial length of the material in meters, $L_b$ is the displacement in meters, $T_a$ is the change in temperature in Celsius, and $\alpha$ is a coefficient for linear expansion.

Write a program that inputs $\alpha$, $L_a$, and $T_a$, then calculates and outputs the linear displacement. If the displacement is positive then output that “The material will expand by” the displacement in meters. If the displacement is negative then output that “The material will contract by” the displacement in meters. You shouldn’t output the displacement as a negative number. Here are some values for $\alpha$ for different materials.

| Material | Coefficient |
|---|---|
| Aluminum | 2.31 x 10^-5 |
| Copper | 1.70 x 10^-5 |
| Glass | 8.50 x 10^-6 |
| Steel | 1.20 x 10^-5 |