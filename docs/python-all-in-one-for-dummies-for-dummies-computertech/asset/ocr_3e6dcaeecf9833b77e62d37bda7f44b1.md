```
camera_preview_window((0, 0, 512, 384))
time.sleep(2)
camera.close()
```

> If you are using VNC to see the GUI of the Raspberry Pi (as we are doing), you need to open up the options of the VNC server in the upper-right corner, go into Options, then down into Troubleshooting and click Enable Direct Capture Mode checkbox. See the “Assembling the Robot” section, later in this chapter.

# Ultrasonic sensor

The ultrasonic detector used in the PiCar-B is a non-contact distance measurement module that works at 40kHz. (See Figure 2-8.)

When provided a pulse trigger signal with more than 10uS through signal pin, the issue issues 8 cycles of 40kHz cycle level and detects the echo. The pulse width of the echo signal is proportional to the measured distance. Simple, yet effective.

![](bbox=[0.22, 0.43, 0.74, 0.68])

FIGURE 2-8: An ultrasonic distance sensor.

The formula used is: Distance = Echo signal high time * Sound speed (340M/S)/2.

In the following code, the call to ultra.checkdisk() calls the software that sets the transmit GPIO bit and then waits for the returning echo, marking the time received. It then calculates the time of transit and reports the distance in meters, which we convert to centimeters.

```
print ()
print ("--------------------------")
print ("Ultrasonic Distance Test")
print ("--------------------------")
```