![](bbox=[0.25, 0.06, 0.75, 0.27])

# Project Hardware

The project uses the EasyBluetooth board (HW Rev. 1.02) manufactured by mikroelektronika (www.mikroe.com). This is a small plug-in board having the following specifications:

+   - RN41 Bluetooth module,
+   - Power select jumper (+5 or +3.3 V),
+   - A +5- to +3.3-V power regulator,
+   - Pull-up jumpers for pins GPIO3, GPIO4, GPIO6, and GPIO7,
+   - Voltage level converter transistor circuits,
+   - Dual in-line package switch for selecting signals for the microcontroller,
+   - IDC10 connector.

The RN41 Bluetooth module operates in two modes: data mode and command mode. The data mode is the default mode, and in this mode, when the module receives data, it simply strips the protocol headers and trailers and passes the raw data to the UART port. Similarly, data to be sent out are famed by the addition of protocol headers and trailers and are passed to the UART for transmission. Thus, the process of data communication is transparent to the microcontroller.

The default configuration of the RN41 Bluetooth module is as follows:

+   - Bluetooth in the slave mode;
+   - Pin code: 1234;
+   - Serial port 115,200 (it is set to 9600 in this project by pulling-up pin GPIO7), eight data bits, no parity, one stop bit;
+   - No flow control.

The module can be configured after putting it into the command mode and sending appropriate ASCII characters. There are two ways to put the module into the command