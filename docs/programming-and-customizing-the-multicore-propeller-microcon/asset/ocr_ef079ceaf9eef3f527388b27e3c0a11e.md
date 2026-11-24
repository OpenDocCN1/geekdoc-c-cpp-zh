in the number that describes the voltage. An 8-bit value can store a number from 0 to 255, which is $2^8 = 256$ different values. A 12-bit value can store $2^{12} = 4096$ different values, ranging from 0 to 4095.

The digitized voltage an ADC returns to indicate a voltage measurement is typically:

digitized voltage = $2^{bis} \cdot$ input voltage/input voltage range (4.1)

For example, with a 12-bit ADC, a 0 to 5 V input range, and a 2.5 V input voltage, the digitized voltage measurement would be:

digitized voltage = 4096 · 2.5/5.0 = 2048 (4.2)

Some ADCs are *single channel*, meaning they have one voltage input. Other ADCs have 2, 4, 8, or even more channels. ADC inputs typically have two flavors: *single-ended* or *differential*. Differential measures the voltage difference between one input and another, typically Vin+ and Vin-; single-ended inputs measure the voltage difference between the input voltage and ground.

# Peripheral 4-Channel ADC Example with the MCP3204

One highly useful ADC object on the Propeller Object Exchange is the MCP3208 object, written by Chip Gracey and optimized and enhanced by Jim Kuhlman. This object uses a cog to communicate with the MCP3208 and is optimized for high speed. It supports the eight-channel Microchip MCP3208 synchronous serial ADC and the four-channel MCP3204. Figure 4-28 shows a schematic of a four-channel MCP3204 connected to some voltage output test circuits and to the Propeller chip.

# Information: Other circuit examples in this chapter were built on the PE Kit 40-Pin DIP platform.

This one was built on the PE Kit PropStick USB platform. The Propeller chip is on the module in the lower-right side of the photo. The 40-Pin DIP platform is recommended, especially for students. Aside from the worthwhile experience of wiring up the entire Propeller system, including voltage regulators, EEPROM program memory, crystal oscillator, reset circuit, and programming connection, the parts in the 40-Pin DIP kit are inexpensive and easy to replace. In contrast, the PropStick USB version is quick and easy to wire, but more expensive to replace because if a project mistake damages one part, the entire module has to be replaced.

Test MCP3208_fast.spin utilizes the MCP3208_fast building block object to acquire four channels of A/D measurements from the MCP3204 ADC, and it displays them in the Parallax Serial Terminal. The test code declares the MCP3208_fast object and gives it the nickname adc. The MCP3208_fast object's documentation comments specify the parameters for the adc.Start call as Start(pin, spin, spin, mode), where dpin is the data pins tied together with a resistor, as shown in Fig. 4-28; cpin is the clock pin, spin is the enable pin, and mode is a parameter that was used in previous revisions of