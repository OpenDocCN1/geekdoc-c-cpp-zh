# Project 5.9—Two-Digit Multiplexed 7-Segment LED

# Project Description

This project is similar to the previous project, but here, multiplexed two digits are used instead of just one digit, and a fixed number is displayed. In this project, number 25 is displayed as an example. In multiplexed LED applications (Figure 5.48), the LED segments of all the digits are tied together, and the common pins of each digit is turned ON separately by the microcontroller. By displaying each digit for several milliseconds, the eye cannot differentiate that the digits are not ON all the time. In this way we can multiplex any number of 7-segment displays together. For example, to display number 53, we have to send 5 to the first digit and enable its common pin. After a few milliseconds, number 3 is sent to the second digit, and the common point of the second digit is enabled. When this process is repeated continuously, the user sees as if both displays are ON continuously.

Some manufacturers provide multiplexed multidigit displays in single packages. For example, we can purchase two-, four-, or eight-digit multiplexed displays in a single package. The display used in this project is the DC56-11EWA which is a red 0.56-in height common-cathode two digit display having 18 pins and the pin configuration as shown in Table 5.10. This display can be controlled from the microcontroller as follows:

+   - Send the segment bit pattern for digit 1 to segments a–g.
+   - Enable digit 1.
+   - Wait for a few milliseconds.
+   - Disable digit 1.
+   - Send the segment bit patter for digit 2 to segments a–g.
+   - Enable digit 2.
+   - Wait for a few milliseconds.
+   - Disable digit 2.
+   - Repeat the above process continuously.

![](bbox=[0.255, 0.695, 0.745, 0.915])