Your task is to simulate a portion of the control software for the vehicle. The input is a sequence of values for the switches and the gear shift, in the following order:

+   - Dashboard switches for left and right sliding door, child lock, and master unlock (0 for off or 1 for activated)
+   - Inside and outside handles on the left and right sliding doors (0 or 1)
+   - The gear shift setting (one of P N D 1 2 3 R).

A typical input would be 0 0 0 1 0 0 0 p.

Print “left door opens” and/or “right door opens” as appropriate. If neither door opens, print “both doors stay closed”.

# Engineering P3.31 Sound level L in units of decibel (dB) is determined by

$L = 20 \log_{10}(\rho/\rho_0)$

where \(\rho\) is the sound pressure of the sound (in Pascals, abbreviated Pa), and \(\rho_0\) is a reference sound pressure equal to \(20 \times 10^{-6}\) Pa (where \(L\) is 0 dB). The following table gives descriptions of certain sound levels.

| Description | Level |
|---|---|
| Threshold of pain | 130 dB |
| Possible hearing damage | 120 dB |
| Jack hammer at 1 m | 100 dB |
| Traffic on a busy roadway at 10 m | 90 dB |
| Normal conversation | 60 dB |
| Calm library | 30 dB |
| Light leaf rustling | 0 dB |

![](bbox=[0.07, 0.4, 0.18, 0.58])

Write a program that reads a value and a unit, either dB or Pa, and then prints the closest description from the list above.

# Engineering P3.32 The electric circuit shown below is designed to measure the temperature of the gas in a chamber.

![](bbox=[0.4, 0.63, 0.75, 0.72])

The resistor R represents a temperature sensor enclosed in the chamber. The resistance \(R_s\), in \(\Omega\), is related to the temperature \(T\), in °C, by the equation

$R = R_0 + kT$

In this device, assume \(R_0 = 100 \, \Omega\) and \(k = 0.5\). The voltmeter displays the value of the voltage, \(V_m\), across the sensor. This voltage \(V_m\) indicates the temperature, \(T\), of the gas according to the equation

$T = \frac{R}{k} - \frac{R_0}{k} = \frac{R_s}{k} \frac{V_m}{V_s - V_m} - \frac{R_0}{k}$