![](bbox=[0.075, 0.085, 0.225, 0.265])

The following table gives descriptions for certain sound levels.

| Description | Level |
| :--- | :--- |
| Threshold of pain | 130 dB |
| Possible hearing damage | 120 dB |
| Jack hammer at 1 m | 100 dB |
| Traffic on a busy roadway at 10 m | 90 dB |
| Normal conversation | 60 dB |
| Calm library | 30 dB |
| Light leaf rustling | 0 dB |

Write a program that reads a value and a unit, either dB or Pa, and then prints the closest description from the list above.

# Science P3.41

The electric circuit shown below is designed to measure the temperature of the gas in a chamber.

![](bbox=[0.4, 0.35, 0.75, 0.44])

The resistor R represents a temperature sensor enclosed in the chamber. The resistance, R, in $\Omega$, is related to the temperature, T, in °C, by the equation

```
R = R_0 + kT
```

In this device, assume $R_0 = 100 \Omega$ and $k = 0.5$. The voltmeter displays the value of the voltage, $V_m$, across the sensor. This voltage indicates the temperature, T, of the gas according to the equation

```
T = \frac{R}{k} - \frac{R_0}{k} = \frac{R_0}{k} \frac{V_m}{V_s - V_m} - \frac{R_0}{k}
```

Suppose the voltmeter voltage is constrained to the range $V_{min} = 12 \text{ volts} \le V_m \le V_{max} = 18 \text{ volts}$. Write a program that accepts a value of $V_m$ and checks that it's between 12 and 18 volts. The program should return a value of $V_m$ in degrees Celsius when $V_m$ is between 12 and 18 and an error message when it isn't.

# Science P3.42

Crop damage due to frost is one of the many risks confronting farmers. The figure below shows a simple alarm circuit designed to warn of frost. The alarm circuit uses a device called a thermistor to sound a buzzer when the temperature drops below freezing. Thermistors are semiconductor devices that exhibit a temperature dependent resistance described by the equation

![](bbox=[0.075, 0.76, 0.225, 0.85])

```
R = R_0 e^{\beta(\frac{1}{T} - \frac{1}{T_0})}
```

where R is the resistance, in $\Omega$, at the temperature, T, in °K, and $R_0$ is the resistance, in $\Omega$, at the temperature $T_0$, in °K. $\beta$ is a constant that depends on the material used to make the thermistor.