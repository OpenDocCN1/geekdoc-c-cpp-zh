In this mode, the LED is turned ON when the microcontroller output port is at logic 1, that is, +5 V. In practice, the output voltage is about 4.85 V, and the value of the resistor can be determined as follows:

$$R = \frac{V_O - V_{LED}}{I_{LED}},$$ (5.2)

where

$V_O$ is the output voltage of the microcontroller port when at logic 1 (+4.85 V).

Thus, the value of the required resistor is $R = \frac{4.85 - 2}{10} = 285 \Omega$. The nearest physical resistor is 290 $\Omega$.

# Project Hardware

The circuit diagram of the project is shown in Figure 5.3. LEDs are connected to PORTC in the current-sourcing mode with eight 290-$\Omega$ resistors. An 8-MHz crystal is

![](bbox=[0.256, 0.423, 0.706, 0.883])

Figure 5.3: Circuit Diagram of the Project.