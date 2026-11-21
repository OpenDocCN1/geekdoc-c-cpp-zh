# Iteration 4.

$x_4 = (0.6597, 0.86806), \Delta_4 = (0.25, 0.25).$

# LP(x_4, \Delta_4):

Minimize
$$-3.09732x_1 - 3.84716x_2 + 10 \max\{0, -0.87040818 + 2.6388x_1 - x_2\}$$
subject to
$$x_1 + 5x_2 \le 5$$
$$0.4097 \le x_1 \le 0.9097, 0.61806 \le x_2 \le 1.11806.$$

An optimal solution to LP(x_4, \Delta_4) is given by x_1 = 0.65887 and x_2 = 0.86823, where \Delta F_{E_4} = 0.021547944 and \Delta F_{EL_4} = 0.022137689, and so R_2 = 0.97336. We therefore accept the new iterate as x_5, and we amplify \Delta_4 to get \Delta_5.

# Iteration 5.

$x_5 = (0.65887, 0.86823), \Delta_5 = (0.5, 0.5).$

# LP(x_5, \Delta_5):

Minimize
$$-3.10098x_1 - 3.84482x_2 + 10 \max\{0, -0.868219353 + 2.63548x_1 - x_2\}$$
subject to
$$x_1 + 5x_2 \le 5$$
$$0.15887 \le x_1 \le 1.15887, 0.36823 \le x_2 \le 1.366823.$$

An optimal solution to LP(x_5, \Delta_5) is given by x_1 = 0.65887 and x_2 = 0.86826, where \Delta F_{E_5} = 0.0 and \Delta F_{EL_5} = 0.0001153. Since \Delta F_{EL_5} is small enough (the direction d_5 = (0, 0.00003)^T is sufficiently small in norm), we stop; the solution (x_1, x_2) = (0.65887, 0.86826) is close enough to the desired KKT point.

# 10.25 Algorithm RSQP applied to Example 10.4.3:

Using superscripts for distinguishing vector iterates from its components, we have for the next iteration: