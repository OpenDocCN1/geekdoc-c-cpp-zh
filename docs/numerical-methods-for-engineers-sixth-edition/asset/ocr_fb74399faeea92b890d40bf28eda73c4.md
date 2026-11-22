![](bbox=[0.36, 0.06, 0.84, 0.4])

FIGURE 8.6

(i.e., \(|g'(\xi)| < 1\)). As indicated by Fig. 8.6, the fact that the \(y_2\) curve is quite flat in the range from \(f = 0.008\) to \(0.08\) means that not only does fixed-point iteration converge, but it converges very rapidly! In fact, for initial guesses anywhere between 0.008 and 0.08, fixed-point iteration yields predictions with percent relative errors less than 0.008% in six or fewer iterations. Thus, this simple approach that requires only one guess and no derivative estimates performs really well for this particular case.

The take-home message from this case study is that even great, professionally-developed software like MATLAB is not always foolproof. Further, there is usually no single method that works best for all problems. Sophisticated users understand the strengths and weaknesses of the available numerical techniques. In addition, they understand enough of the underlying theory so that they can effectively deal with situations where a method breaks down.

# PROBLEMS

# Chemical/Bio Engineering

+   8.1. Perform the same computation as in Sec. 8.1, but for acetone (a = 14.09 and b = 0.0994) at a temperature of 400 K and \(\rho\) of 2.5 atm. Compare your results with the ideal gas law. Use any of the numerical methods discussed in Chaps. 5 and 6 to perform the computation. Justify your choice of technique.

+   8.2. In chemical engineering, plug flow reactors (that is, those in which fluid flows from one end to the other with minimal mixing along the longitudinal axis) are often used to convert reactants into products. It has been determined that the efficiency of the conversion can sometimes be improved by recycling a portion of the

product stream so that it returns to the entrance for an additional pass through the reactor (Fig. P8.2). The recycle rate is defined as

\(R = \frac{\text{volume of fluid returned to entrance}}{\text{volume leaving the system}}\)

Suppose that we are processing a chemical A to generate a product B. For the case where A forms B according to an autocatalytic reaction (that is, in which one of the products acts as a catalyst or stimulant for the reaction), it can be shown that an optimal recycle rate must satisfy