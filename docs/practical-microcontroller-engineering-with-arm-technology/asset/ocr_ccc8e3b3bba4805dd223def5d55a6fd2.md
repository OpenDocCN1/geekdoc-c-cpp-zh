method can be directly applied in the frequency domain to make all designs and analyses easier. Some complicated calculations in the time domain, such as integrations and differentials, can be replaced by the divisions and multiplications in the frequency domain or in the Laplace domain.

Regularly, three transformations are important to our system design: the D(s), G(s), and H(s).

The D(s) is the Laplace transformation of PID controller D(t)=Kp+Ki∫dt+Kd d/dt. In the frequency domain, this controller becomes D(s)=Kp+KI/s+Kd s.

The G(s) is the Laplace transformation of the physical plant G(t). Basically most motor systems can be considered or approximated as linear systems and their transformation functions can be represented by the first or the second-order differential equations in the form of K/(1+ts) and τ is the time constant.

In most motor control systems, the feedback transformation function H(s) can be considered as a linear coefficient Kf used to convert the encoder/tachometer position/velocity feedback output to the corresponding input variable.

Based on Figure 10.57, the overall transfer function for the complete closed-loop control system can be derived as

+   - The error E(s)=S(t)-H(t)Y(s).
+   - The closed-loop output Y(s)=D(s)G(s)E(s)=D(s)G(s) [S(s)-H(s)Y(s)].
+   - So the Y(s)=D(s)G(s)S(s)-D(s)G(s)H(s)Y(s).

Finally the overall closed-loop transfer function is equal to

\(\frac{Y(s)}{S(s)} = \frac{D(s)G(s)}{1 + D(s)G(s)H(s)} = \frac{sK_0 + K}{s(1 + \tau s)G(s)H(s) + s(1 + \tau s)}\)

This is a one-zero and two-pole system with zero = -K/K0 and two poles: s1 = 0 and s2 = -1/τ. In most actual applications, the plant transfer function G(s) can be simplified to

\(G(s) = \frac{K}{1 + \tau s}\)

The open-loop transfer function D(s)G(s)H(s) is an important function used to design the complete closed-loop control system.

The regular PID control system design method and procedure are as follows:

+   1. Collect the encoder or tachometer feedback values based on a sequence of PWM outputs applied to a motor system (including the driver and motor) when the motor is working in an open-loop condition (as we did in Section 10.3.8.1).
+   2. Identify the dynamic model of the plant G(s) based on the collected encoder or tachometer values and the corresponding PWM output values applied on the motor system in step 1 by using the MATLAB® Identification Toolbox™.
+   3. Based on the identified dynamic model in step 2, use either Ziegler–Nichols method or MATLAB® Control System Toolbox™ to design the desired PID controller.
+   4. After the PID controller is designed, use the MATLAB® SIMULINK® method to perform simulation to obtain the optimal PID parameters by tuning these control gain parameters.