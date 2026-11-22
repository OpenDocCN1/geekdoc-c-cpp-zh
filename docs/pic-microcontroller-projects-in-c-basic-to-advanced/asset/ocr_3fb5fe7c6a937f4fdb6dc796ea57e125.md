# Project 6.9—Temperature and Relative Humidity Measurement

# Project Description

This project demonstrates how the ambient temperature and relative humidity can be measured and then displayed on an LCD.

In this project, the SHT11 relative humidity and temperature sensor chip is used. This is a tiny eight-pin chip with dimensions 4.93 × 7.47 mm and thickness 2.6 mm, manufactured by Sensirion (http://www.sensirion.com). A capacitive sensor element is used to measure the relative humidity, while the temperature is measured by a band-gap sensor. A calibrated digital output is given for ease of connection to a microcontroller. The relative humidity is measured with an accuracy of ±4.5%RH, and the temperature accuracy is ±0.5 °C.

Because the sensor is very small, it is available as mounted on a small printed circuit board for ease of handling. Figure 6.67 shows a picture of the SHT11 sensor.

The sensor is operated with four pins. Pin 1 and pin 4 are the supply voltage and ground pins. Pin 2 and pin 3 are the data and clock pins, respectively. The clock pin synchronizes all the activities of the chip. It is recommended by the manufacturers that the data pin should be pulled high through a 10 K resistor, and a 100 nF decoupling capacitor should be connected between the power lines.

The SHT11 is based on serial communication where data are clocked in and out, in synchronization with the SCK clock. The communication between the SHT11 and a microcontroller consists of the following protocols (see the SHT11 data sheet for more detailed information).

# RESET

At the beginning of data transmission, it is recommended to send a RESET to the SHT11 just in case the communication with the device is lost. This signal consists of sending nine

![](bbox=[0.35, 0.68, 0.68, 0.92])

Figure 6.67: The SHT11 Temperature and Relative Humidity Sensor.