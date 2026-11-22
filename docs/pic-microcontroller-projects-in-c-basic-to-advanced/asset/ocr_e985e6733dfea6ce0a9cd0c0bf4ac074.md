![](bbox=[0.296, 0.083, 0.729, 0.273])

# Figure 7.16: Device “Bluetooth Testing”.

+   - Open “Bluetooth Devices” on the PC. Select “Add a Device”. You should see the device name “Bluetooth Testing” (Figure 7.16). Double click on this device, and the program will ask you to enter the pairing code (Figure 7.17). Enter “1234” (Figure 7.18). The master should now connect to our slave device.

You are now ready to send messages to the slave device. The messages can be sent by finding the COM port that the Bluetooth is using on the PC for outgoing data. Open “Bluetooth Devices” on the PC. Then, “Open Settings”, click “COM Ports” and see which port is assigned for outgoing data. In Figure 7.19, COM17 is the required port.

Now, we can send data via COM17 to our Bluetooth module. Start the Hyperterm terminal emulation software and type COM17 for “Connect using”. Select 9600 Baud, 8 bits, no

![](bbox=[0.196, 0.583, 0.833, 0.893])

# Figure 7.17: Asking the Pairing Code.