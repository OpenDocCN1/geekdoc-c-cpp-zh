![](bbox=[0.22, 0.08, 0.78, 0.33])

# The COLLECTOR Processor

The COLLECTOR processor consists of a PIC18F258 microcontroller with a built-in CAN module and an MCP2551 transceiver chip. The microcontroller is operated from an 8-MHz crystal. The MCLR input is connected to an external reset button. Analog input AN0 of the microcontroller is connected to a LM35DZ-type semiconductor temperature sensor. The sensor can measure temperature in the range 0–100 °C and generates an analog voltage directly proportional to the measured temperature, that is, the output is 10 mV/°C. For example, at 20 °C, the output voltage is 200 mV.

The CAN outputs (RB2/CANTX and RB3/CANRX) of the microcontroller are connected to the TXD and RXD inputs of an MCP2551-type CAN transceiver chip. The CANH and CANL outputs of this chip are connected directly to a twisted cable terminated CAN bus. MCP2551 is an eight-pin chip that supports data rates up to 1 Mb/s. The chip can drive up to 112 nodes. An external resistor connected to pin 8 of the chip controls the rise and fall times of CANH and CANL so that EMI can be reduced. For high-speed operation, this pin should be connected to the ground. A reference voltage equal to VDD/2 is output from pin 5 of the chip.

# The DISPLAY Processor

As in the COLLECTOR processor, the DISPLAY processor consists of a PIC18F258 microcontroller and an MCP2551 transceiver chip. The microcontroller is operated from an 8-MHz crystal. The MCLR input is connected to an external reset button. The CAN outputs (RB2/CANTX and RB3/CANRX) of the microcontroller are connected to the TXD and RXD inputs of the MCP2551. Pins CANH and CANL of the transceiver chip are