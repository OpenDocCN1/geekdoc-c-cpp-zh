+   - On the opened Options wizard, click on the Debug tab.
+   - Make sure that the debugger shown in the Use: box is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

Perform the following operations to add the TivaWare™ peripheral driver library into the project:

+   - Go to the Project pane and right click on the Source Group 1 item, and select the Add Existing Files to Group 'Source Group 1' menu item.
+   - Browse to the folder where the library file is located, which is `C:\ti\TivaWare_C_Series-2.0.1.11577\driverlib\rvmdk`. Then select the library file driverlib.lib and click on the Add button. Click on the Close button to finish this step.

Now run the project to test the CAN function. As the project runs, the blue LED is on first and then the green LED is turning on. This sequence means that the transmit interrupt is occurred first and then the receiving process is complete. Four LEDs PB3~PB0 are turned on one by one in a sequence to indicate that all four data values, 1,2,4, and 8, have been received.

# 10.3 THE QUADRATURE ENCODER INTERFACE (QEI)

A quadrature encoder that can also be called a two-phase incremental encoder converts linear displacement into a pulse signal. By monitoring both the number of pulses and the relative phase of the two signals, you can track the position, direction of rotation, and speed. In addition, a third channel, or index (Z-channel) signal, can be used to indicate the absolute start position (position 0) of the rotation and used to reset the position counter.

The TM4C123GH6PM microcontroller includes two quadrature encoder interface (QEI) modules, QEI0 and QEI1. Each QEI module interprets the code produced by a quadrature encoder wheel to integrate position over time and determine direction of rotation. In addition, it can capture a running estimate of the velocity of the encoder wheel.

# 10.3.1 Introduction to Quadrature Encoder

Typically two types of encoders are very popularly used in most applications: linear and rotary. Linear encoders are used for items moving only in a single dimension or direction, and they convert the linear position into an electronic signal. These often are used in conjunction with actuators. Rotary encoders are used for items moving around an axis, like a motor, and convert the rotary positions or angles into electronic signals. Since the rotary encoders are more popular and widely implemented in the motor-related manufactures, such as automobiles and robots, we concentrate our discussions in this type of encoder in this section.

There are three common types of rotary encoders:

+   - Absolute Position Encoder
+   - Incremental Position Encoder
+   - Incremental Sinusoidal Encoder