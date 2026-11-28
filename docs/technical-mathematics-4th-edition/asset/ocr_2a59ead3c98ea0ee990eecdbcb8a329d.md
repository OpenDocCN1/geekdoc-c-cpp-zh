# **EXAMPLE 14.40**

Find each of the following products.
(a) \(2(\cos 15^\circ + j \sin 15^\circ) \cdot 5(\cos 80^\circ + j \sin 80^\circ)\), (b) \(6 \angle 30^\circ \cdot 3 \angle 60^\circ\),
(c) \(4 \sqrt{2/3} \cdot 1.5 \angle 0.5\), and (d) \((3e^{j1.2})(5e^{j0.3})\).

# SOLUTIONS

(a) \(2(\cos 15^\circ + j \sin 15^\circ) \cdot 5(\cos 80^\circ + j \sin 80^\circ)\)
\(= 2 \cdot 5[\cos(15^\circ + 80^\circ) + j \sin(15^\circ + 80^\circ)]\)
\(= 10(\cos 95^\circ + j \sin 95^\circ)\)

(b) \(6 \angle 30^\circ \cdot 3 \angle 60^\circ = 6 \cdot 3 \angle 30^\circ + 60^\circ = 18 \angle 90^\circ\)
\(= 18(\cos 90^\circ + j \sin 90^\circ)\)
\(= 18(0 + j \cdot 1) = j18\)

(c) \(4 \sqrt{2/3} \cdot 1.5 \angle 0.5 = 4(1.5) \sqrt{2/3} + 0.5 = 6 \sqrt{2.8}\)

(d) \((3e^{j1.2})(5e^{j0.3}) = 3(5)e^{(1.2 + 0.3)j} = 15e^{j1.5}\)

![](bbox=[0.24, 0.4, 0.3, 0.45])

**NOTE** When complex numbers are written in exponential form, \(z = re^{i\theta}\), you must have \(\theta\) in radians. Complex numbers written in polar form, \(z = r \text{ cis } \theta\), may have \(\theta\) in either degrees or radians.

# DIVISION

Division uses a similar process. Again, we will use the exponential form from Section 14.4 to show that

\(\frac{z_1}{z_2} = \frac{r_1 e^{i\theta_1}}{r_2 e^{i\theta_2}} = \frac{r_1}{r_2} e^{i(\theta_1 - \theta_2)}\)

The results for both the exponential and polar forms are summarized as follows.

![](bbox=[0.32, 0.65, 0.38, 0.68])

# QUOTIENT OF TWO COMPLEX NUMBERS

The quotient of two complex numbers \(z_1 = r_1 \text{ cis } \theta_1 = r_1 / \sqrt{z_1} = r_1 e^{i\theta_1}\) and \(z_2 = r_2 \text{ cis } \theta_2 = r_2 / \sqrt{z_2} = r_2 e^{i\theta_2}\) is

\(\frac{z_1}{z_2} = \frac{r_1(\cos \theta_1 + j \sin \theta_1)}{r_2(\cos \theta_2 + j \sin \theta_2)}\)
\(= \frac{r_1}{r_2}[\cos(\theta_1 - \theta_2) + j \sin(\theta_1 - \theta_2)]\)

or \(= \frac{r_1 / \theta_1}{r_2 / \theta_2}\)
\(= \frac{r_1 / \theta_2 - \theta_2}{r_2 / \theta_2}\)

or \(= \frac{r_1 e^{i\theta_1}}{r_2 e^{i\theta_2}} = \frac{r_1}{r_2} e^{i(\theta_1 - \theta_2)}\)