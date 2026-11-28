
If we want to divide, then

\[
\frac{z_1}{z_2} = \frac{r_1 e^{j\theta_1}}{r_2 e^{j\theta_2}} = \frac{r_1}{r_2} e^{j(\theta_1 - \theta_2)}
\]

### EXAMPLE 14.36

Divide \(9e^{2.3j}\) by \(2e^{4.3j}\).

**SOLUTION** \(\frac{9e^{2.3j}}{2e^{4.3j}} = \frac{9}{2} e^{(2.3 - 4.3)j} = 4.5e^{-1.1j}\)

If you want to express the angle in the answer between 0 and \(2\pi\) (\(0 \le \theta < 2\pi\)), then let \(\theta = 2\pi - 1.1\), or, using a calculator,

| PRESS | DISPLAY |
| :--- | :--- |
| 2 \(\pi\) ... | 6.2831853 |
| 1.1 ... | 5.1831853 |

Thus, \(4.5e^{-1.1j}\) could be expressed as \(4.5e^{5.2j}\).

The last property involves raising a complex number to a power and the properties \((b^m)^n = b^{mn}\) and \((ab)^m = a^m b^m\).

\[
z^n = (re^{j\theta})^n = r^n e^{jn\theta}
\]

### EXAMPLE 14.37

Calculate \((4e^{2.3j})^5\).

**SOLUTION** \((4e^{2.3j})^5 = 4^5 e^{5(2.3j)} = 1,024e^{11.5j} \approx 1,024e^{5.2j}\)

Since 11.5 is greater than \(2\pi\), we subtracted \(2\pi\) to get an angle of 5.2, which is between 0 and \(2\pi\).

![](img/dc317dd5d49b1e251f8b6236a66beb18_729_0.png)

### APPLICATION ELECTRONICS

### EXAMPLE 14.38

Given that \(I = 5.8e^{-0.4363j}\) A and \(Z = 8.5e^{1.047j}\Omega\), calculate \(V = IZ\).

**SOLUTION** Since \(V = IZ\), we want to determine the product of the given numbers.

\[
V = (5.8e^{-0.4363j})(8.5e^{1.047j}) = (5.8)(8.5)e^{-0.4363j + 1.047j}
\]

\[
= 49.3e^{0.6107j}
\]

The voltage is \(49.3e^{0.6107j}\) V.

### EXAMPLE 14.39

If \(V_C = 78.3e^{-j37.25^\circ}\text{ V}\) and \(X_C = 87.0e^{-j65.00^\circ}\Omega\), and \(V_C = IX_C\), determine \(I\).

**SOLUTION** Since \(V_C = IX_C\), then \(I = \frac{V_C}{X_C}\), and so we need to divide.

\[
I = \frac{V_C}{X_C} = \frac{78.3e^{-j37.25^\circ}}{87.0e^{-j65.00^\circ}}
\]

\[
= \frac{78.3}{87.0} e^{-j37.25^\circ - (-j65.00^\circ)}
\]

\[
= 0.9e^{j27.75^\circ}
\]

So, we have determined that \(I = 0.9e^{j27.75^\circ}\text{ A}\).

## EXERCISE SET 14.4

In Exercises 1–12, express each complex number in exponential form.

- 1. \(3(\cos \frac{3\pi}{2} + j \sin \frac{3\pi}{2})\)
- 2. \(7(\cos 1.4 + j \sin 1.4)\)
- 3. \(2(\cos 60^\circ + j \sin 60^\circ)\)
- 4. \(11(\cos 320^\circ + j \sin 320^\circ)\)
- 5. \(1.3(\cos 5.7 + j \sin 5.7)\)
- 6. \(9.5(\cos 2.1 + j \sin 2.1)\)
- 7. \(3.1(\cos 25^\circ + j \sin 25^\circ)\)
- 8. \(10.5(\cos 195^\circ + j \sin 195^\circ)\)
- 9. \(8 + 6j\)
- 10. \(12 - 5j\)
- 11. \(-9 + 12j\)
- 12. \(-8 - 12j\)

In Exercises 13–16, express each number in rectangular and polar form.

- 13. \(5e^{0.5j}\)
- 14. \(8e^{j19}\)
- 15. \(2.3e^{j423}\)
- 16. \(4.5e^{j7\pi/6}\)

In Exercises 17–34, perform each of the indicated operations.

- 17. \(2e^{j1} \cdot 6e^{j2}\)
- 18. \(3e^{j1} \cdot 4e^{j2}\)
- 19. \(e^{j3} \cdot 2.4e^{j6}\)
- 20. \(1.5e^{j1} \cdot 0.2e^{j7}\)
- 21. \(7e^{j3} \cdot 4e^{j7}\)
- 22. \(3.6e^{j4} \cdot 2.5e^{j1}\)
- 23. \(8e^{j2} \div 2e^{j1}\)
- 24. \(28e^{j5} \div 7e^{j3}\)
- 25. \(17e^{j3} \div 4e^{j8}\)
- 26. \(8.5e^{j4} \div 2e^{j3}\)
- 27. \((3e^{j2})^4\)
- 28. \((4e^{j3})^5\)
- 29. \((2.5e^{j5})^4\)
- 30. \((7.2e^{j3})^5\)
- 31. \((4e^{j6})^{1/2}\)
- 32. \((16e^{j6})^{1/4}\)
- 33. \((6.25e^{j4})^{1/2}\)
- 34. \((1.728e^{j1})^{1/3}\)

Solve Exercises 35–44.

- 35. **Electronics** The voltage in an ac circuit is represented by the complex number \(V = 56.5 + 24.1j\text{ V}\). Express this complex number in exponential form.
- 36. **Electronics** Express the current \(I = 4.90 - 4.11j\text{ A}\) in exponential form.
- 37. **Electronics** Express the impedance \(Z = 135 \angle -52.5^\circ\Omega\) in exponential and rectangular forms.
- 38. **Electronics** Express the capacitive reactance \(X_C = 40.5 \angle -\pi/2\Omega\) in exponential and rectangular forms.
- 39. **Electronics** Given that \(I = 12.5e^{-0.7256j}\text{ A}\) and \(Z = 6.4e^{j1.4285}\Omega\), find \(V = IZ\).
- 40. **Electronics** Given that \(I = 4.24e^{-0.5627j}\text{ A}\) and \(X_L = 28.5e^{-j1.5708}\Omega\), find \(V_L = IX_L\).
- 41. **Electronics** If \(V = 115e^{-0.2145j}\text{ V}\) and \(Z = 2.5e^{0.5793j}\Omega\), find \(I\), given that \(V = IZ\).
- 42. **Electronics** If \(V_R = 35.1e^{1.3826j}\text{ V}\) and \(I = 0.78e^{0.3826j}\text{ A}\), find \(R\), given that \(V_R = IR\).
- 43. **Electronics** If \(V = 122.4e^{0.2551j}\text{ V}\) and \(I = 36e^{-0.8189j}\text{ A}\), find \(Z\), given that \(V = IZ\).
- 44. **Electronics** If \(V_L = 119.7e^{0.7254j}\text{ V}\) and \(I = 4.2e^{0.1246j}\text{ A}\), find \(X_L\).

### [ IN YOUR WORDS ]

- 45. Describe how to change a complex number in rectangular form to its equivalent complex number in exponential form.
- 46. Describe how to change a complex number in exponential form to its equivalent complex number in rectangular form.

## 14.5 OPERATIONS IN POLAR FORM; DE MOIVRE'S FORMULA

Multiplication, division, and powers of complex numbers are easily performed when the numbers are written in exponential form. They are just as easily performed when the numbers are in polar form. Remember the relationship between the exponential and polar forms.

\[
re^{j\theta} = r(\cos \theta + j \sin \theta)
\]

### MULTIPLICATION

Again, we will let \(z_1 = r_1 e^{j\theta_1}\) and \(z_2 = r_2 e^{j\theta_2}\) be two complex numbers. We know that

\[
z_1 z_2 = r_1 r_2 e^{j(\theta_1 + \theta_2)}
\]

so in polar form, this would be

\[
r_1(\cos \theta_1 + j \sin \theta_1) \cdot r_2(\cos \theta_2 + j \sin \theta_2) = r_1 r_2 [\cos(\theta_1 + \theta_2) + j \sin(\theta_1 + \theta_2)]
\]

Using the alternative way of writing the polar form of a complex number, we have

\[
r_1 \angle \theta_1 \cdot r_2 \angle \theta_2 = r_1 r_2 \angle (\theta_1 + \theta_2)
\]

Notice that the angles do not have to be written in radians. Angles can be in either degrees or radians.

### PRODUCT OF TWO COMPLEX NUMBERS

The product of two complex numbers \(z_1 = r_1(\cos \theta_1 + j \sin \theta_1) = r_1 \angle \theta_1 = r_1 e^{j\theta_1}\) and \(z_2 = r_2(\cos \theta_2 + j \sin \theta_2) = r_2 \angle \theta_2 = r_2 e^{j\theta_2}\) is

\[
z_1 z_2 = [r_1(\cos \theta_1 + j \sin \theta_1)][r_2(\cos \theta_2 + j \sin \theta_2)] = r_1 r_2 [\cos(\theta_1 + \theta_2) + j \sin(\theta_1 + \theta_2)]
\]

\[
= r_1 \angle \theta_1 \cdot r_2 \angle \theta_2 = r_1 r_2 \angle (\theta_1 + \theta_2)
\]

\[
= r_1 r_2 e^{j(\theta_1 + \theta_2)}
\]

### EXAMPLE 14.40

Find each of the following products.

(a) \(2(\cos 15^\circ + j \sin 15^\circ) \cdot 5(\cos 80^\circ + j \sin 80^\circ)\), (b) \(6 \angle 30^\circ \cdot 3 \angle 60^\circ\), (c) \(4 \angle 2.3 \cdot 1.5 \angle 0.5\), and (d) \((3e^{j1.2})(5e^{j0.3})\).

### SOLUTIONS

(a) \(2(\cos 15^\circ + j \sin 15^\circ) \cdot 5(\cos 80^\circ + j \sin 80^\circ)\)

\[
= 2 \cdot 5[\cos(15^\circ + 80^\circ) + j \sin(15^\circ + 80^\circ)]
\]

\[
= 10(\cos 95^\circ + j \sin 95^\circ)
\]

(b) \(6 \angle 30^\circ \cdot 3 \angle 60^\circ = 6 \cdot 3 \angle (30^\circ + 60^\circ) = 18 \angle 90^\circ\)

\[
= 18(\cos 90^\circ + j \sin 90^\circ)
\]

\[
= 18(0 + j \cdot 1) = j18
\]

(c) \(4 \angle 2.3 \cdot 1.5 \angle 0.5 = 4(1.5) \angle (2.3 + 0.5) = 6 \angle 2.8\)

(d) \((3e^{j1.2})(5e^{j0.3}) = 3(5)e^{(1.2 + 0.3)j} = 15e^{j1.5}\)

![](img/dc317dd5d49b1e251f8b6236a66beb18_732_0.png)

**NOTE** When complex numbers are written in exponential form, \(z = re^{j\theta}\), you must have \(\theta\) in radians. Complex numbers written in polar form, \(z = r \text{ cis } \theta\), may have \(\theta\) in either degrees or radians.

### DIVISION

Division uses a similar process. Again, we will use the exponential form from Section 14.4 to show that

\[
\frac{z_1}{z_2} = \frac{r_1 e^{j\theta_1}}{r_2 e^{j\theta_2}} = \frac{r_1}{r_2} e^{j(\theta_1 - \theta_2)}
\]

The results for both the exponential and polar forms are summarized as follows.

![](img/dc317dd5d49b1e251f8b6236a66beb18_732_1.png)

### QUOTIENT OF TWO COMPLEX NUMBERS

The quotient of two complex numbers \(z_1 = r_1 \text{ cis } \theta_1 = r_1 \angle \theta_1 = r_1 e^{j\theta_1}\) and \(z_2 = r_2 \text{ cis } \theta_2 = r_2 \angle \theta_2 = r_2 e^{j\theta_2}\) is

\[
\frac{z_1}{z_2} = \frac{r_1(\cos \theta_1 + j \sin \theta_1)}{r_2(\cos \theta_2 + j \sin \theta_2)}
\]

\[
= \frac{r_1}{r_2}[\cos(\theta_1 - \theta_2) + j \sin(\theta_1 - \theta_2)]
\]

or

\[
= \frac{r_1 \angle \theta_1}{r_2 \angle \theta_2} = \frac{r_1}{r_2} \angle (\theta_1 - \theta_2)
\]

or

\[
= \frac{r_1 e^{j\theta_1}}{r_2 e^{j\theta_2}} = \frac{r_1}{r_2} e^{j(\theta_1 - \theta_2)}
\]
