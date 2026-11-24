
## TABLE 5-1 SUMMARY OF PERTINENT XBEE SETTINGS

| COMMAND CODE | MEANING & USE |
|---|---|
| **Networking & Security** | |
| CH | Channel: Sets the operating frequency channel within the 2.4 GHz band. This may be modified to find a clearer channel or to separate XBee networks. |
| ID | PAN ID: Essentially, the network ID. Different groups of XBee networks can be separated by setting up different PANs (personal area networks). |
| DL | Destination Low Address: The destination address where the transmitted packet is to be sent. We will use this often to define which node receives data. A hexadecimal value of FFFF performs a broadcast and sends data to all nodes on the PAN. The default value is 0. |
| MY | Source Address: Sets the address of the node itself. This will be used often in all our configurations. The default value is 0. |
| **Sleep Modes** | |
| SM | Sleep Mode: Allows the sleep mode to be selected for low power consumption (<10 µA). While we won't use it, a good choice is 1—Pin Hibernate. This would allow an output of the Propeller to put the XBee to sleep (using the Sleep Request pin) when it is not sending or expecting data. |
| **Serial Interfacing** | |
| BD | Interface Data Rate: Sets baud rate of the serial data into and out of the XBee. |
| AP | API Enable: Switches the XBee from transparent mode (AT) to a framed data version where the data must be manually framed with other information, such as address and checksum. This is a powerful mode and will be explored in this chapter. |
| RO | Packetization Timeout: In building a packet to be transmitted, the XBee waits a set length of time for another character. If not received in the set time, the packet is sent. This is why as we typed characters, each was sent and echoed back. This can be important to change if you have multiple units sending data to one node to ensure that all data sent is received as a single transmission from one unit; otherwise, you may get data from various nodes intermixed. |
| **I/O Settings** | |
| D0 – D8 | Sets the function of the I/O pins on the XBee, such as digital output, input, ADC, RTS, CTS, and others. |
| IR | Sample Rate: The XBee can be configured to automatically send data from digital I/O or ADCs. It requires the receiving node to be in API mode and the data parsed for the I/O values. |
| **Diagnostics** | |
| DB | Received Signal Strength: The XBee can be polled to send back the RSSI level of the last packet received. |
| EC | CCA Failures: The protocol performs clear channel assessment (CCA)—that is, it listens to the RF levels before it transmits. If it cannot get an opening, the packet will fail and the CCA counter will be incremented. |
| EA | ACK Failures: If a packet is transmitted but receives no acknowledgement that data reached the destination, EA is incremented. The XBee performs two retries before failure. Additional retries can be added by using the RR setting. |
| AT Command Options | |
| CT | AT Command Timeout: Once in command mode, this sets how long of a delay before returning to normal operation. |
| GT | Guard Time: When switching into AT command mode, this defines how long the guard times should be (absence of data before the command line) so that accidental mode change is not performed. |

By changing DL to 1, data is intended for an XBee at address 1. The default settings on XBees are a DL of 0 and an MY of 0. Previously, we were sending data to a node at address 0 from a node at address 0 and vice versa. Be aware, the XBee actually does receive data, sees it is not the intended node, and then dumps it instead of passing it to the DOUT pin (to which the RX LED is connected).

Let's now try configuring using the Terminal window. Due to timeouts, you may have to type a little fast, so you may need a few attempts. Enter the following lines—do not type what is in parentheses. Press enter after each line except for +++.

- (Wait three seconds since you typed anything last—this is guard time.)
- +++ (Do not press ENTER.)
- (Wait a few more seconds and you should see that it is now in command mode.)
- ATDL (Requests the current DL value; it should return 1)
- ATDL 0 (Sets the DL address to 0)
- ATDL (Again requests the DL address, which should be 0)
- ATCN (Exits AT command mode)
- Hello World?

If all went well, you should once again be getting echoes after changing the destination address back to 0. The waiting before and after the +++ is called the guard time, and it ensures that if a string containing +++ is sent, the unit won't flip into command mode inadvertently.

> **Tip:** Permanent changes? Using the Modem Configuration feature of the X-CTU software, all changes saved to nonvolatile memory and will still be in place after cycling power. Using the AT commands, the settings will revert to original values after cycling power, unless the ATWR (write) command is sent to write to nonvolatile memory.

The important aspect here is that just as we sent data strings to the XBee for configuration changes, so can your Propeller configure the XBee through code. Multiple commands can be used in one line by separating them with commas. For example, the following sets DL to 0 and exits command mode: ATDL 0, CN.

## TRY THESE!

- Try changing your MY address to 1 and sending data. You should see the remote unit receive and transmit, but you get nothing back. Why?
- Change your DL to FFFF. This is the broadcast address—any nodes on your network would receive it. Be sure to set MY back to 0 for the loop-back to work!
- Use the command ATND (Network Discovery). After a few seconds, you should see a list of other nodes in the network, including their MY address, two lines of the physical address (like a MAC address), and the RSSI level in hexadecimal.
- Use the command ATED (Energy Detect). You should see a list of about 11 hexadecimal values. This is the energy level seen on the various channels. Higher values are less noisy—a value such as 5A (hexadecimal), for example, converts to a level of –90 dBm.
- Use the Configuration tab to restore the XBee to its default values when done testing, or use the AT command ATRE, followed by ATWR, to save to memory.

## UPDATING THE XBee VERSIONS

Just a note about the version of the XBees: In the Modem Configuration tab, you can see the version of firmware on your XBee, such as 1083, 10A5, or 10CD. Later versions are more capable. The majority of this chapter requires at least 1083. The firmware on the XBee can be updated by selecting a new version, checking Always update firmware, and clicking Write, but this requires more data lines than we have available with our configurations. A board such as the XBIB-U from Digi International or the WRL-08687, the XBee Explorer, from www.sparkfun.com (which can also double as a carrier board) is recommended. These boards can be used for direct USB access to the XBee as well as changing the firmware, and they supply power to the XBee.

Now that we can send and receive data and configure the XBee, we are ready to start using Spin and the Propeller to communicate via the XBee.

## Sending Data from the Propeller to the PC

In this section we will equip a remote Propeller/XBee system with a couple of sensors and then transmit the data from the sensors back to the base XBee to send the data to the PC for monitoring. The base can be the Propeller using serial pass-through, using the Prop Plug to the XBee, or using a dedicated XBee-to-PC board, as previously mentioned. The sensors used for testing are Parallax's HM55B compass module and the PING))) ultrasonic range finder. These devices will eventually assist in our robot project, but you are free to modify the code to use any of the sensors previously explored in this text.

Additional equipment:

- HM55B Compass Module
- PING))) Ultrasonic Range Finder
- Or other sensors as desired, with appropriate code

Figure 5-10 is an image of the nodes. Even though we don't need to just yet, we will use this opportunity to set the DL address of the remote unit to 0 to ensure it is sending data to the base unit.

- Connect the PING))) sensor and HM55B compass on the remote unit as shown in Fig. 5-11. If a different I/O pin is used, update the pin numbers accordingly in the CON section of the code. Connect the LEDs as well; we will use them shortly.
- For the base unit XBee, open and clear the X-CTU Terminal window. Open the COM port if closed. Having that port in use will help ensure the correct Propeller is programmed.
- Download Simple_PC Monitoring_from_Remote.spin to the remote unit.
- Monitor the remote unit's LEDs—they should blink rapidly a few times after several seconds as the XBee is configured.
- Monitor the base unit's Terminal window. A "ready" message should be displayed, then the readings of the sensors should be reported every half-second.
- Test the compass bearing. It should read 0 to 8191 (roughly) as you rotate it, with 0 being approximately magnetic north.
- Test the range finder by placing an object in front and moving it in and out. The PING))) sensor will report distances from roughly 30 to 3000 mm (3 cm to 3 m).
- If either sensor fails to respond properly, check your connections and code.

**Tips:** The range finder has a fairly large angle of emission and detection. Test this by putting an object to the side of range finder and going in and out to determine how wide the angle is at different distances.

After initializing the XBee and compass, there is a three-second delay, +++ is sent followed by another three-second delay and the string of "ATDL 0, CN." Finally, a byte of 13 representing a CR or ENTER key is sent. The destination address is set to 0 and command mode is exited (CN) in exactly the same fashion as you did in the Terminal window.
