# OBJ

```
```
vp : "Conduit" ; Transfers data to/from PC
qs : "QuickSample" ; Samples INA continuously in 1
; Cog up to 20Msps
PUB Go | yawAdc
vp.register(qs.sampleINA(@frame,1)) ' Sample INA into <frame> array
vp.share(@yawAdc,@yawADC) ' Share the <freq> variable
...
```
```

To display the data as shown in Fig. 4-41

+   - Load Test Gyro with ViewPort.spin into the Propeller chip.
+   - Click ViewPort's Connect button.
+   - Click the lsa.tab.
+   - Click the Plot button next to io in the ViewPort overview table.

# Asynchronous Serial

Sensors that communicate with asynchronous serial protocols are typically equipped with microcontroller coprocessors. Examples of such asynchronous serial sensors include the Parallax GPS module and RFID reader shown in Fig. 4-42.

The Propeller chip uses asynchronous serial signaling to communicate with the Parallax Serial Terminal. The serial communication activity is visible on I/O pin P30 in Fig. 4-41. That's the Propeller chip transmitting serial messages that contain ViewPort data to the USB adapter on its way to the PC. For most Propeller boards, there is a USB-to-serial converter in the Propeller's programming tool that converts incoming USB

![](bbox=[0.08, 0.7, 0.9, 0.92])

Figure 4-42 GPS and RFID modules.