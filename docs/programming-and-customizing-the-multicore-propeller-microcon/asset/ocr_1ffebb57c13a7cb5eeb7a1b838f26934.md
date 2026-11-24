![](bbox=[0.075, 0.125, 0.535, 0.315])

![](bbox=[0.585, 0.115, 0.925, 0.315])

Figure 4-21 Ultrasonic Distance Sensor and dual-axis accelerometer.

typically in the 38 kHz range. Whenever the infrared detector inside the TV senses infrared flashing on and off at 38 kHz, it sends a low signal; otherwise, it sends a high signal. The infrared remote control counts the amount of time it transmits the 38 kHz signals to control the pulses that the receiver inside the TV sends to the TV's microcontroller. The microcontroller's firmware knows how to interpret these pulses and controls the TV accordingly. Radio control (also abbreviated RC) signals for RC cars, boats, and planes can also be monitored for the pulses they send with a Propeller microcontroller. This makes it possible to give programmed intelligence to remote-controlled hobby applications.

The MeMSic 2125 Accelerometer and Ping))) Ultrasonic Distance Sensor provide two examples of sensors that communicate with pulse durations. Both of these devices send pulses to the microcontroller, and the pulse durations (the amount of time the pulses they send last) provide measurements of physical quantities. In the case of the Ping))), it provides an indication of the distance to an object; in the case of the accelerometer, it provides acceleration information, which can, in turn, be used to indicate velocity and position, or just simple tilt by measuring the acceleration due to gravity.

# PING))) ULTRASONIC DISTANCE SENSOR—OBJECT EXCHANGE EXAMPLE

Figure 4-22 shows how a microcontroller gets a distance measurement from the Ping))) Ultrasonic Distance sensor. The microcontroller has to send the Ping))) sensor a pulse to make it emit an ultrasonic chirp. The duration of the pulse the Ping))) sensor sends in reply represents the time it takes for the ultrasonic chirp to make a round trip between the sensor and a nearby object. Knowing the speed of sound in air, the application code can use this time measurement to calculate the distance. The Ping))) sensor requires a pulse that's at least 2 µs, and returns a pulse that can last anywhere from 115 µs to 18.5 ms. Immediately after the microcontroller sends the pulse to initiate the chirp, it has to change its I/O pin direction from output to input and then measure the Ping))) sensor's reply pulse that indicates the chirp's round trip time.