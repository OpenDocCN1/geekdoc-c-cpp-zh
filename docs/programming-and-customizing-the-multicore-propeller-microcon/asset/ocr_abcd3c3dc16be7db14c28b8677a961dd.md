+   - Ensure the HM55B compass is mounted facing forward and that it is away from large current loads, such as batteries and servos. The magnetic fields will cause problems with proper compass bearing.
+   - The PING))) sensor is mounted using the PING))) Mounting Bracket Kit. Manually rotate the servo to find the center prior to mounting the bracket. Mount the cable header so that servo rotation does not hit it (the servo turns further manually than with the code—about 45 degrees each way).
+   - A battery supply was used on the tilt controller as well for untethered operation.

# OVERVIEW OF SYSTEM OPERATION

Tilt Controller: This is used to read the Mesmic 2125 accelerometer module, calculate right and left motor drives based on inclination, and then send drive values to the bot. The tilt controller, shown on Fig. 5-22, also receives data from the bot and uses the PING))) range measurements to light the eight Demo Board LEDs, showing distances of 100 mm for local range indication. Pressing the pushbutton will send a panning map instruction to the bot to map the area in front of it for display by the TV graphics node. This node has a MY address of 0 and a DL address of 1 (the bot).

Bot: This controls all function of the networked bot shown in Fig. 5-23, including:

+   - Accepting drive values for motor drive. Should no data be received for 1.5 s, the bot will stop and blink the red LED.

![](bbox=[0.16, 0.53, 0.87, 0.89])

Figure 5-22 Tilt-controller board with Memisc 2125 Accelerometer.