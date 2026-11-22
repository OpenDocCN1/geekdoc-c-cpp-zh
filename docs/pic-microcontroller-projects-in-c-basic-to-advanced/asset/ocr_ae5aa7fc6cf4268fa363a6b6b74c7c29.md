![](bbox=[0.18, 0.06, 0.82, 0.52])

# Figure 6.97: Circuit Diagram of the Project.

every 5 s and compares it with the desired value. If the desired value is higher than the measured value, then the heater is turned ON. If on the other hand the measured value is higher than the desired value, then the heater is turned OFF. An LCD display shows the measured temperature continuously. If the absolute difference between the desired value and the measured value is > 2 °C, then the buzzer sounds every 5 s as an alarm and remains ON as long as the temperature is high or low. The buzzer will turn OFF when the difference between the desired value and the actual value is < 2 °C.

# Project Hardware

Figure 6.97 shows the circuit diagram of the project. The LCD is connected to PORTC as in the previous projects. An LM35 analog temperature sensor chip is connected to the analog input pin AN0 (RA0). A 4 × 4 keypad is connected to PORTC. The buzzer is connected to pin RE1. The heater is controlled using a transistor and a relay connected to pin RD0 of the microcontroller.