# 14.6 COMPLEX NUMBERS IN AC CIRCUITS

In direct current (dc) circuits, the basic relation between voltage and current is given by Ohm's law. If V is the voltage across a resistance R, and I is the current flowing through the resistor, then Ohm's law states that

$V = IR$

In alternating current (ac) circuits, there is a very similar equation. If V is the voltage across an impedance Z, and I is the current flowing through the impedance, then we have the relationship

$V = IZ$

The main difference in these equations is that the dc circuits are expressed as real numbers. Using complex numbers with the ac equations allows them to take the same simple form as the dc equations, except that all quantities are complex numbers. We will examine some of those relationships in this section.

![](bbox=[0.08, 0.4, 0.3, 0.52])

Impedance is the opposition to alternating current produced by a resistance R, an inductance L, a capacitance C, or any combination of these. When a sinusoidal voltage V of a given frequency f is applied to a circuit of constant resistance R, constant capacitance C, and constant inductance L, the circuit, like the one in Figure 14.17, is an RLC circuit.

In Figure 14.17, the opposition to the current produced by the inductance is called the inductive reactance X_L and the opposition to the current produced by the capacitance is the capacitive reactance X_C. The reactance X is a measure of how much the capacitance and inductance retard the flow of current in an ac circuit and is the difference between the capacitive reactance and the inductive reactance. Thus,

$X = X_L - X_C$

![](bbox=[0.08, 0.55, 0.3, 0.72])

The impedance, resistance, and reactance can be represented by a vector impedance triangle. The angle \(\phi\) between Z and R is the phase angle. In the complex plane, we can represent the resistance along the real axis and the reactance along the imaginary axis as shown in Figure 14.18 Thus,

$Z = R + jX = R + j(X_L - X_C)$
$= Z \angle \phi$

From our study of complex numbers, you can see that the magnitude of the impedance is \(|Z| = \sqrt{R^2 + X^2}\) and \(\tan \phi = \frac{X}{R}\).

When the common circuit components of resistor, inductor, and capacitor are expressed as complex numbers they can be treated in much the same way as pure resistances are treated in Ohm's law. In such a case, Ohm's law is stated as \(i = \frac{v}{Z}\) where i is the effective current, v is the applied voltage, and Z is the