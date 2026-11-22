Usually, the A Type connector is connected to a host and the B Type connector is to a device. But the host controls the entire serial communication process, including the power up, transmission parameters, and starting and ending of the communications.

Three types of connectors provide different lifetime capacities or sizes. The standard and mini connectors were designed for less than daily connections, with a design lifetime of 1500 insertion/removal cycles. Microconnectors are designed for the lifetime of the connector and have been improved to 10,000 cycles.

The USB On-The-Go (OTG) is a specification first used in late 2001, which allows USB devices to act as a host and allows other USB devices like a USB flash drive, digital camera, mouse, or keyboard to be attached to them as a device.

Since the USB is a relatively complicated device, we cannot use a single chapter to give a complete introduction about this. One can go to related sites to get more details about this device. In this chapter, we only provide a quick introduction and mainly concentrate on the working principle and protocol as well as hardware interfaces about the USB.

# 9.4.1 The Hardware Configuration of the USB Devices

As we mentioned, the USB connectors and cables can be categorized to Standard Type, MiniType, and MacroType. The electrical specifications and signals for these USB connector types can be illustrated in Tables 9.15 and 9.16.

In the Standard Type shown in Table 9.15, four shielded wires are used and they are: +5 V power, D-, D+, and Ground. Unlike RS232, in which two wires such as Tx and Rx are used to transmit and receive serial signals separately, the D+ and D– are twisted together to transmit and receive a differential signal. On the transmission side, a differential '1' is transmitted when the D+ is pulling up and over 2.8 V and D– is pulling down and less than 0.3 V, and the difference between the D+ and the D– is >2.5 V. Similarly, a '0' is transmitted when the D– is pulling up and over 2.8 V and the D+ is pulling down and less than 0.3 V. On the receive side, a differential '1' is received if the D+ is 0.2 V greater than D–, and a '0' is received if the D+ is 0.2 V less than the D–.

Table 9.15. USB signals (Standard).

| Pin Number | Color | Function |
|---|---|---|
| 1 | Red | VBUS (5V) |
| 2 | White | D– |
| 3 | Green | D+ |
| 4 | Black | GND |

Table 9.16. USB signals (Mini & Macro).

| Pin Number | Color | Function |
|---|---|---|
| 1 | Red | VBUS (5V) |
| 2 | White | D– |
| 3 | Green | D+ |
| 4 | Brown | ID |
| 5 | Black | GND |