![](bbox=[0.15, 0.05, 0.85, 0.4])

Figure 7.178: Using the LMD18200T for DC Motor Control.

Instead of using four transistors, we could have used a motor controller chip, for example, LMD18200T (Figure 7.178). This chip is connected directly to the motor. For fixed speed applications, we can apply logic 1 to the PWM input. The DIR input controls the motor direction.

# Project 7.23—A Homemade Optical Encoder For Motor Speed Measurement

Optical encoders are used as sensors in motor speed and position control applications. There are several types of optical sensors available, such as incremental sensors, absolute sensors, and linear sensors. The encoder technology is not covered in this book and interested readers can search the Internet for further information and manufacturers' datasheets.

In this project, we will look at the design of an optical sensor to measure and display the speed of a motor. In the design, a round-shaped plate is attached to the motor shaft whose speed is to be measured. Holes are made on this plate at equal distances around the corner of the plate (Figure 7.179). A light source (e.g. infrared) emits light that passes through the holes as the plate rotates. At the other side of the plate, a light detector senses when a hole passes in front of it. This information is then passed to a microcontroller that counts the number of holes passing in front of the detector at a given time interval. This reading is then converted into motor speed.