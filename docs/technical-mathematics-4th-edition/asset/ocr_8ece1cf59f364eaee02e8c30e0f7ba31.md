# APPLICATION ELECTRONICS

# EXAMPLE 10.27

In the household current of Example 10.26, what is the current when t = 1.32 s?

SOLUTION From Example 10.26 we know that Imax = 2.5 A and f = 60 Hz. So, I = Imax sin 2πft = 2.5 sin 120πt describes the current. When t = 1.32 s, I = 2.378 A.

![](bbox=[0.1, 0.3, 0.3, 0.5])

There are three different relationships that exist between a voltage V and a current I in an ac circuit. These three relationships are shown in Figure 10.37. In an ac circuit that contains only resistance, the current and voltage are in phase with each other. This means that both are at the same time and both reach their maximum value at the same time. This is shown in Figure 10.37a.

In an ac circuit containing only inductance, the voltage leads the current by 1/4 cycle, as shown in Figure 10.37b. In this case, the current and voltage are said to be 90° (π/2 rad) out of phase, since 90° is 1/4 cycle. This is also referred to by stating that the current lags the voltage by 90°.

Figure 10.37c demonstrates the relationship between the current and the voltage in a circuit that contains only capacitance. The current leads the voltage by 90° (π/2 rad) or 1/4 cycle.

In an ac circuit that contains resistance, inductance, and capacitance in series, the instantaneous voltages across the circuit elements are VR, VL, and VC respectively. At any moment, the applied voltage V = VR + VL + VC. Because VR, VL, and VC are out of phase with one another, this formula holds only for instantaneous voltages. The phase angle φ can be determined from the relationship tan φ = (VLmax - VCmax) / VRmax or φ = tan^-1 ((VLmax - VCmax) / VRmax).

# Figure 10.37

# APPLICATION ELECTRONICS

# EXAMPLE 10.28

A capacitor, inductor, and resistor are connected in series with a 120-V, 60-Hz power source. If VRmax = 135 V, VLmax = 190 V, and VCmax = 90 V, graph the instantaneous voltage curve for the capacitance, inductance, resistance, and applied voltage and determine the phase angle.

SOLUTION The equation for the resistance is determined from the equation VR = VRmax sin ωt. Since VRmax = 135 V and ω = 2πf = 120π, we have VR = 135 sin 120πt. The inductance leads the current by 90° or π/2 rad, so VL = 190 sin (120πt + π/2). Similarly, since the capacitance lags the current by 90°, we have VC = 90 sin(120πt - π/2). Each of these curves and V = VR + VL + VC are shown in Figure 10.38. The phase angle φ is determined from tan φ = (VLmax - VCmax) / VRmax = (190 - 90) / 135 = 0.74, so φ = tan^-1 0.74 = 36.5° or 0.638 rad.