
## 3. Peniel method

In the following lines is exposed the Peniel Method, which is a method of low computational cost and therefore its associated algorithm and circuit can be implemented in a small robot. It is important to highlight that only one microcontroller is used to implement this method.

### 3.1 Mathematical model

In [Gunarathne et al, 1997, 1998, 2002; Gonzalez & Jiménez, 2010b] is exposed that the reverberations within a plate follow the next expression.

$$A(t) = Ae^{-B \cdot t} + D$$ (1)

where A is related to the first echo amplitude, B to the rate of decay of reverberations, C to the timing of the first echo from the start of the scan and D to the signal-to-noise ratio.

In [Gunarathne et al, 2002] is mentioned that knowing the decay coefficient (B) the material can be identified. Moreover, in [Allin, 2002] is illustrated that there are several methods that are based on the decay coefficient to identify the material. This variable is important because it only depends on the attenuation and acoustic impedance of the material, if the thickness is kept constant. In most of the solids, the attenuation is low and its effect is negligible in comparison with the acoustic impedance. Based on this material can be identified if the acoustic impedance is known. In the following lines we present a novel method developed to estimate indirectly the decay coefficient B and therefore it can be used to identify the material of solid plates.

Without losing generality, in (1) we assume that D=0 and C=0. If it is sought the time interval during A(t) is greater than or equal to a value w, then the equation which express this is:

$$A(t) \ge w$$ (2)

Replacing (1) in (2) and taking into account the considerations that were made with respect C and D, we obtained:

$$Ae^{B \cdot t} \ge w$$ (3)

After some algebra we obtained:

$$t \le \frac{\ln\left(\frac{A}{w}\right)}{B}$$ (4)

It means that in the time interval $$\left[ 0, \frac{\ln\left(\frac{A}{w}\right)}{B} \right]$$ the exponential function is greater than or equal to w. The duration of this time interval is defined as $t_a$, and then for the previous case it can be said that:

$t_d \le \frac{\ln(A/w)}{B}$ (5)

The left side term in the expression (3) is an artificial signal which fits the received ultrasonic echo (see page 3). If the received ultrasonic echo is amplified by a Gain G, so will the exponential function (3). Thus it is obtained from (3):

\( G \cdot Ae^{-B \cdot t} \ge w \) (6)

It leads to expressions similar to those obtained in (4) and (5):

\( t \le \frac{\ln(G \cdot A / w)}{B} \) (7)

\( t_d = \frac{\ln(G \cdot A / w)}{B} \) (8)

Therefore, for two signals with similar A values, the t_d duration is inversely proportional to the decay coefficient B. It can be seen in figure 1 for the case when A = 1, w = 0.5, and B = 1000, 2000, 3000 and 4000. Additionally, it is shown the behavior of G of the difference between $t_d$ and $t_{dst}$. This let us to conclude that $t_d$ can be used to characterize a material if G, A and w are known.

![](img/0d4685a922a097ef5678003d775e0a5f_468_0.png)

Fig. 1. The variation of the time interval duration depending on the gain. For this case, the time interval is the time during an exponential signal is above 0.5 (w)

Now, if it is used two different gain values (G1 and G2) for the same signal, the equation (8) yields:

$$t_{d1} = \frac{\ln\left(\frac{G_1 \cdot A}{w}\right)}{B}$$ (9)

$$t_{d2} = \frac{\ln\left(\frac{G_2 \cdot A}{w}\right)}{B}$$ (10)

If G1<G2 and (9) is subtracted from (10), it is obtained:

$$t_{d2} - t_{d1} = \frac{\ln\left(\frac{G_2 \cdot A}{w}\right)}{B} - \frac{\ln\left(\frac{G_1 \cdot A}{w}\right)}{B}$$ (11)

$$t_{d2} - t_{d1} = \frac{\ln\left(\frac{G_2 \cdot A}{w}\right) - \ln\left(\frac{G_1 \cdot A}{w}\right)}{B}$$ (12)

$$t_{d2} - t_{d1} = \frac{\ln\left(\frac{G_2}{G_1}\right)}{B}$$ (13)

$$t_{d2} - t_{d1} = \Delta t_1 = \frac{\ln\left(\frac{G_2}{G_1}\right)}{B}$$ (14)

$$\Delta t_1 = \frac{\ln(G_r)}{B}$$ (15)

where $G_r = \frac{G_2}{G_1}$

As it can be seen (14) does not depend on A and therefore is only necessary to know G2 and G1 to find B from $\Delta t_1$. Moreover, if there are two signals from different materials, even though G2 and G1 are not known, the material can be identified from the difference between the correspondent $\Delta t$s. In figure 2 is shown the behavior of $\Delta t$ as a function of B for different values of $G_r$.

As it can be seen in the figure 2 the duration increment of the time interval ($\Delta t$) depends on B if $G_r$ is kept constant. Also, it can be recognized that if B is kept constant, high values of $G_r$ result in high increases on the duration of the time interval ($\Delta t$).

### 3.2 The electronic circuit and the algorithm

One of the conditions to identify the material using the expression (8) of the Peniel Method, is that those signals compared in terms of the behavior of the time interval durations should have a similar value A (See equation 1). To meet this requirement it has been used circuit in the figure 3. This circuit is called clustering circuit. Despite the fact that by means of (14) the material can be identified without knowing A, the clustering circuit is used to make more robust the method.

![](img/0d4685a922a097ef5678003d775e0a5f_470_0.png)

Fig. 2. Behavior of the duration increment of the time interval (Δt), in function of the decay coefficient for values of G1=10, 20, 30 and G2= 20, 30, 40

### 3.2.1 Clustering algorithm and circuit

This circuit is formed by four amplifiers, four comparators and a microcontroller. Each amplifier has different gains. The gain grows in the direction of AMP4, i.e., the smaller and higher gains belong to the AMP1 and AMP4 amplifiers, respectively. Each amplifier represents a group, in this manner AMP3 represents the group 3 and group 2 is represented by AMP2

The output of the amplifiers goes to the respective comparators. The threshold (w) is the same for the last three comparators and a little bit higher for the first comparator (AMP1). The echo signal belongs to the group which has the amplifier with lower gain but with its comparator activated. In this manner a signal which activates the comparator three only belongs to the group three if the respective comparators of AMP1 and AMP2 are not activated.

The output of each comparator goes to the microcontroller and once this detects low levels on any comparator, it identifies what is the amplifier with lower gain which has its comparator activated and therefore it identifies the group the signal belongs to. Consequently, those signals with similar peak amplitude, A (see equation 1), will be in the same group. In this manner is met the requirement that the A value should be similar between signals which are compared in terms of the duration of the time interval.

![](img/0d4685a922a097ef5678003d775e0a5f_471_0.png)

Fig. 3. Clustering circuit to assure that the A value is similar in signals which are compared in terms of duration of the time interval. The abbreviation Amp refers to the amplifier and Comp to the comparator

### 3.2.2 The Peak voltage detection circuit and the algorithm

In addition to the previous mentioned circuit also the system has a circuit that allows knowing the peak value of the received echo. This peak value is an estimation of A, which is also a parameter of the expression (1) and therefore can be used to identify the material. The associated circuit is shown in Figure 4. The AMP1, 2, 3 and 4 are the same as the circuit of Figure 3. The ENV1, 2, 3 and 4 are envelope detectors, whose function is conditioning the signal before is sent to the microcontroller. The CD4052 is a multiplexer. The exit of each comparator goes to a specific input of the CD4052, and the output of this latter in the pin 3 goes to the microcontroller.

As mentioned above, the clustering circuit identifies which group the signal belongs to; this information is used by the microcontroller to select which of the four envelope detectors should be used to find the peak amplitude. This selection is done by means of the CD4052. Once the microcontroller has chosen the right envelope detector and captured the correspondent signal, it proceeds to search the peak value by successive analog to digital conversions and comparison.

![](img/0d4685a922a097ef5678003d775e0a5f_471_1.png)

Fig. 4. Electronic circuit for calculating an estimated value of A. AMP1, AMP2, AMP3 and AMP4 are the same as in Figure 3. ENV means envelope detector
