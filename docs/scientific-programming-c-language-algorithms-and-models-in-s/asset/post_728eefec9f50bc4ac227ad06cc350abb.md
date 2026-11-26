
following form:

```
\left\{\begin{array}{l} m_A \ddot{\vec{r}}_A(t) = -\frac{m_A m_G}{r_{AB}(t)^3} \vec{r}_A(t) + \frac{m_A m_G}{r_{AB}(t)^3} \vec{r}_{AB}(t) \\ m_B \ddot{\vec{r}}_B(t) = -\frac{m_B m_G}{r_B(t)^3} \vec{r}_B(t) - \frac{m_A m_G}{r_{AB}(t)^3} \vec{r}_{AB}(t) \end{array}\right. \quad (10.8)
```

where \(m_A\) and \(m_B\) are the masses of the two planets, \(M\) is the solar mass, \(G\) is the gravitational coupling constant (with dimensions \(\left[ \frac{L^3}{M T^2} \right]\)), \(\vec{r}_A(t)\) and \(\vec{r}_B(t)\) are the vectors pointing from the sun to the planets, while \(\vec{r}_{AB}(t)\) is oriented from planet \(A\) to planet \(B\). For each vector the corresponding symbol without the arrow indicates its modulus. For example, \(r_A(t) = (x_A(t)^2 + y_A(t)^2)^{\frac{1}{2}}\) is the modulus of the vector \(\vec{r}_A(t)\), where \(x_A(t)\) and \(y_A(t)\) are the two components of \(\vec{r}_A(t)\). The four second order scalar differential equations are coupled.

Before elaborating on the equations (10.8), we first mention some fundamental facts. In the simple case of the one body problem, Newton's force takes the simple form \(\vec{F}(t) = -\frac{m m_G}{r(t)^3} \vec{r}(t)\), and the angular momentum in the direction \(z\), perpendicular to the plane of motion, has the form \(L = (\vec{r} \wedge m \dot{\vec{r}})_z = m(x v_y - y v_x)\), and is conserved. In this case, the system can be solved analytically.

In order to avoid any problems due to large numbers creating possible overflows, it is useful to introduce the astronomical units. In astronomical units (AU), the unit length is close to the length of the larger semi-axis of the orbit of the Earth around the sun. By convention it takes on the value 1 AU = \(1.496 \, 10^{13}\) cm (we do not need a number with more significant digits). The time unit is equal to a year, i.e., \(3.156 \, 10^7\)s. In Table 10.1 we give some interesting data concerning the planets of the solar system (note that the solar mass is about \(1.989 \, 10^{33}\)g). In astronomical units we have that

```
GM = 4\pi^2 \frac{(\text{AU}^3)}{\text{year}^2}
```

i.e., a reasonable number of order 10. In these units, it is easier to keep the code under control.

We rewrite (10.8) by dividing the first and the second relations by the solar mass \(M\). At the same time we also insert a factor \(M\) in both the numerator and the denominator of the contributions proportional to \(\vec{r}_{AB}(t)\):

```
\left\{\begin{array}{l} m \ddot{\vec{r}}_A(t) = -\frac{m}{M} \frac{M_G}{r_A(t)^3} \vec{r}_A(t) + \frac{m}{M} \frac{m}{M} \frac{M_G}{r_{AB}(t)^3} \vec{r}_{AB}(t) \\ M \ddot{\vec{r}}_B(t) = -\frac{m}{M} \frac{M_G}{r_B(t)^3} \vec{r}_B(t) - \frac{m}{M} \frac{M}{M} \frac{M_G}{r_{AB}(t)^3} \vec{r}_{AB}(t) \end{array}\right.
```

## Table 10.1 Mass, radius, period and the larger semi-axis of the planets of the solar system.

| planet | mass (g) | radius (cm) | period (year) | max semi-axis (AU) |
|---|---|---|---|---|
| Mercury | $3.303 \cdot 10^{26}$ | $2.439 \cdot 10^8$ | $2.409 \cdot 10^{-1}$ | $5.871 \cdot 10^7$ |
| Venus | $4.870 \cdot 10^{27}$ | $6.050 \cdot 10^8$ | $6.152 \cdot 10^{-1}$ | $7.233 \cdot 10^{-1}$ |
| Earth | $5.976 \cdot 10^{27}$ | $6.378 \cdot 10^8$ | $1.000 \cdot 10^0$ | $1.000 \cdot 10^0$ |
| Mars | $6.418 \cdot 10^{26}$ | $3.397 \cdot 10^8$ | $1.882 \cdot 10^0$ | $1.524 \cdot 10^0$ |
| Jupiter | $1.899 \cdot 10^{30}$ | $7.140 \cdot 10^9$ | $1.186 \cdot 10^1$ | $5.205 \cdot 10^0$ |
| Saturn | $5.686 \cdot 10^{29}$ | $6.000 \cdot 10^9$ | $2.946 \cdot 10^1$ | $9.575 \cdot 10^0$ |
| Uranus | $8.66 \cdot 10^{28}$ | $2.615 \cdot 10^9$ | $8.401 \cdot 10^1$ | $1.931 \cdot 10^1$ |
| Neptune | $1.03 \cdot 10^{29}$ | $2.43 \cdot 10^9$ | $1.648 \cdot 10^2$ | $3.021 \cdot 10^1$ |
| Pluto | $1.000 \cdot 10^{25}$ | $1.2 \cdot 10^8$ | $2.477 \cdot 10^2$ | $3.991 \cdot 10^1$ |

At this point it is natural to define mass ratios and a reduced coupling constant as :

\(\mu_A \equiv \frac{m_A}{M}, \quad \mu_B \equiv \frac{m_B}{M}, \quad \Gamma \equiv MG.\)

If we insert these definitions in the previous equations, we find that

\(\left\{\begin{array}{ c }
\mu_A \ddot{\vec{r}}_A(t) = -\mu_A \Gamma \frac{\vec{r}_A(t)}{r_A(t)^3} + \mu_A \mu_B \Gamma \frac{\vec{r}_{AB}(t)}{r_{AB}(t)^3}, \\
\mu_B \ddot{\vec{r}}_B(t) = -\mu_B \Gamma \frac{\vec{r}_B(t)}{r_B(t)^3} - \mu_A \mu_B \Gamma \frac{\vec{r}_{AB}(t)}{r_{AB}(t)^3}.
\end{array}\right.\) (10.9)

In this formulation, there are not very large or very small numbers: the numerical study of the motion equations is less risky.

## Hands on 10.6 - Two planets

![](img/570d1241c963f2cc16893c13be889b10_317_0.png)

Write a numerical integration program that solves equations (10.9) (for example, use the Runge-Kutta method). A possible choice to keep things simple (though not very realistic) is \(\mu_A = 0.01\) and \(\mu_B = 0.001\): table 10.1 could help to choose more reasonable values. A possible approach could be start by neglecting the interaction between the two planets (for example, by multiplying the two contributions in \(\vec{r}_{AB}\) in the motion equations by a coupling constant \(\epsilon\), that we will set equal to zero in a first phase). This allows us to study the two planets orbiting independently around the sun. Finally, by adiabatically (i.e., very slowly) turning on the interaction, we can analyze its effects. Another interesting assignment could be to study numerically the conservation of the energy and of the momentum. It is also possible to plan the launch of a space probe such that it reaches a chosen (planetary) destination.

We have discussed here a problem for which the analytic approach does not provide us with all the interesting information: in this case the numerical approach makes a crucial contribution.

## 10.5 Software tools: gnuplot

We already saw some graphs, and we discussed how a graphical analysis of numerical data is often very useful.

Any graphics program should be able to satisfy our relatively small needs (even though some programs might be more appropriate than others): the details are not particularly important. Just to give an example, we discuss here gnuplot. This program is freely available on the Internet (http://www.gnuplot.info) For the experts, gnuplot is not a GPL licensed program, but, as mentioned on their site, «gnuplot is freeware in the sense that you don't have to pay for it». The advantage of gnuplot is that it is a simple and clear program. Moreover, it can be easily managed by means of control files (which are often very useful).

More specifically, to give an idea of what a truly free program entails, we quote from the Copyright file of the gnuplot distribution: «Permission to use, copy, and distribute this software and its documentation for any purpose with or without fee is hereby granted, provided that the above copyright notice appear in all copies and that both that copyright notice and this permission notice appear in supporting documentation.» So, gnuplot can be downloaded from the Internet and installed on your computer without paying any fee. It is a freely distributed software. Various versions exist for Linux, Windows and other operating systems.

As an example, we discuss here some arbitrary¹ elementary gnuplot commands. After invoking gnuplot we obtain a command line with a prompt, gnuplot>. Here we can perform various tasks. For example, we can plot functions or data files in two or three dimensions, or perform fits of data to some functional behavior by means of interpolation operations.

We can plot a function defined by gnuplot itself,

```
gnuplot> plot sin(x)
```

or a user-defined function

```
gnuplot> f(x) = x * cos(x)
gnuplot> plot f(x)
```

¹There are important commands that we do not mention here. Use the help command of gnuplot to search for commands and understand their syntax.

Note that, as a default, the output appears on screen, in a dedicated window. We can also plot the data contained in a file. By default, the first column of the data file is plotted on the x-axis and the second one on the y-axis.

A plot is drawn for each value:

```
gnuplot> plot 'file.dat'
```

Note that the quotes are crucial. gnuplot is very sensitive to the correct use of quotes. Moreover, the quotes are needed in many contexts.

To use the third column for the x-axis and the fifth for the y-axis and obtain a plot with lines instead of points, we need to write

```
gnuplot> plot 'file.dat' using 3:5 with lines
```

We can also plot functions of the values in the columns. In this case, we need to include the entire expression between parentheses and the number of the column should be preceded by a dollar sign. The following command plots four times the difference between the second and the third column on the x-axis and three times the product of the fifth and seventh column on the y-axis:

```
gnuplot> plot 'file.dat' u (4*($3-$2)):(3*$5+$7) with p 3
```

We abbreviated using simply to u and points to p. In gnuplot each command can be abbreviated to its minimal unambiguous length (keeping in mind its position: in different contexts p stands for plot or for points). If we insert a command in a file (say first_file.gp), we can execute it with the line (scripting)

```
gnuplot> load 'first_file.gp'
```

The call command is very similar to the load command. In the call command the columns need to be preceded by a double dollar sign as numbers preceded by a single dollar sign are interpreted as parameters. For more details we refer the interested reader to the program manual.

In the syntax we have shown so far, the limits of the plots are determined automatically by the program. These limits can also be specified by the user with the commands xrange and yrange. Alternatively, we can explicitly mention the limits for the x and y-axis by means of commands like

```
gnuplot> plot [2:3] [4:6] 'file.dat' u 6:(2*$7)
```

The first couple of parentheses contains the limits of the x-axis (first the minimum value of x is indicated, and after the colon, the maximum value), and the second the limits for the y-axis. In case we just want to specify the limits of the y-axis we need to use the syntax [:][4:6]. The command
