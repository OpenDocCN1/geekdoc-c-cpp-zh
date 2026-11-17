Suppose the voltmeter voltage is constrained to the range $V_{min} = 12$ volts \(\le V_m \le V_{max} = 18$ volts. Write a program that accepts a value of $V_m$ and checks that it's between 12 and 18. The program should return the gas temperature in degrees Celsius when $V_m$ is between 12 and 18 and an error message when it isn't.

# Engineering P3.33

Crop damage due to frost is one of the many risks confronting farmers. The figure below shows a simple alarm circuit designed to warn of frost. The alarm circuit uses a device called a thermistor to sound a buzzer when the temperature drops below freezing. Thermistors are semiconductor devices that exhibit a temperature dependent resistance described by the equation

![](bbox=[0.12, 0.21, 0.25, 0.29])

$R = R_0 e^{\beta(\frac{1}{T} - \frac{1}{T_0})}$

where $R$ is the resistance, in $\Omega$, at temperature $T$, in $^\circ$K, and $R_0$ is the resistance, in $\Omega$, at the temperature $T_0$, in $^\circ$K. $\beta$ is a constant that depends on the material used to make the thermistor.

![](bbox=[0.45, 0.36, 0.75, 0.53])

The circuit is designed so that the alarm will sound when

\(\frac{R_2}{R + R_2} < \frac{R_4}{R_3 + R_4}\)

The thermistor used in the alarm circuit has $R_0 = 33,192 \Omega$ at $T_0 = 40^\circ$C, and $\beta = 3,310^\circ$K. (Notice that $\beta$ has units of $^\circ$K. Recall that the temperature in $^\circ$K is obtained by adding $273^\circ$ to the temperature in $^\circ$C.) The resistors $R_2$, $R_3$, and $R_4$ have a resistance of $156.3 k\Omega \doteq 156,300 \Omega$.

Write a C++ program that prompts the user for a temperature in $^\circ$F and prints a message whether or not the alarm will sound at that temperature.

# Engineering P3.34

A mass $m = 2$ kilograms is attached to the end of a rope of length $r = 3$ meters. The mass is whirled around at high speed. The rope can withstand a maximum tension of $T = 60$ Newtons. Write a program that accepts a rotation speed $v$ and determines if such a speed will cause the rope to break. Hint: $T = mv^2/r$.

# Engineering P3.35

A mass $m$ is attached to the end of a rope of length $r = 3$ meters. The rope can only be whirled around at speeds of 1, 10, 20, or 40 meters per second. The rope can withstand a maximum tension of $T = 60$ Newtons. Write a program where the user enters the value of the mass $m$, and the program determines the greatest speed at which it can be whirled without breaking the rope. Hint: $T = mv^2/r$.