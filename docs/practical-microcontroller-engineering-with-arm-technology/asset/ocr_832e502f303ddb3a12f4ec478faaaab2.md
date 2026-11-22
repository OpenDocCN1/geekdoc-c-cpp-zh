writing address (11010000B) and the reading address (11010001B). Here we defined the upper 7-bit address 1101000 (0x68) since they are identical for both writing and reading addresses. This address will be further processed to get the writing and the reading address when used inside the different subroutines later.

3. A local 8-bit unsigned integer variable error is declared in the main program, and this variable is used to hold the returned error code when calling subroutines later.

4. The codes in lines 15~20 are used to initialize and configure GPIO ports and pins related to the I2C module operations. In line 15, the GPIO Ports B and F are enabled and clocked since we need to use some LEDs to display the running results via these two ports and pins.

5. The code in line 16 has nothing to do except delaying a period of time to make the GPIO Ports B and F initialization process done and both ports are stable.

6. In line 21, the subroutine I2C1_Init( ) is called to initialize and configure the I2C module 1.

7. The subroutine I2C1_Write( ) is executed in line 22 to send commands to the slave RTC to initiate the data communications between the master (MCU) and the slave RTC. The point to be noted is that the second argument is the slave address and the third argument is the data value to be sent to the slave. Both parameters’ values are 0 and since the address of the SECONDS register in the BQ32000 is 0x00 (see Section 8.4.10.1) and the first data value is zero since we do not want to transmit any data to the slave RTC, but instead we need to get the current seconds in time from the slave.

8. If this subroutine returned an error, the three-color LED connected to the PF3~PF1 is ON to indicate this situation in line 23.

9. In line 24, the I2C1_Read( ) subroutine is called to continuously read the seconds values from the SECONDS register in the slave BQ32000. The first argument of this subroutine is the slave address, and the second argument is the data value with a value of 0.

10. The T2C1_Init( ) subroutine starts at line 26, and this subroutine is used to initialize and configure the I2C module 1 and related GPIO Ports and pins.

11. In lines 28 and 29, the I2C module and the GPIO Port A are enabled and clocked since we need to use PA7 and PA6 as alternate function, exactly as I2C function, to work as SDA and SCL wires to transfer data and clock for the I2C module 1.

12. Both PA7 and PA6 pins are set to 1 in the GPIOAFSEL register to indicate that both pins are working as alternate functions in line 30.

13. In line 31, the GPIOPCTL register is configured with 0x33000000 to indicate that both PA7 and PA6 are working as I2C function (refer to Table 8.23). In that table, the number (3) in the parentheses is the encoding that must be programmed into the PMCx field in the GPIO Port Control (GPIOPCTL) register to assign I2C signals to the specified GPIO port pins.

14. Both PA7 and PA6 pins are configured to work as digital function pins in line 32.

15. The PA7 pin is configured as an open drain pin in line 33 since this pin is used to transfer serial data signals via the SDA wire, and it must be configured in this way.

16. In line 34, the I2C module 1 is configured to work as a master device by setting bit 4 (MFE) in the I2CMCR register (refer to Figure 8.53).

17. The TPR value in the I2CMasterTimer Period Register (I2CMTPR) is set to 0x7 to generate a 100 Kbps bit rate for the SCL signal (refer to Section 8.4.6 and Table 8.21) when the system clock is 16 MHz (SCL_PER2 = 1 + (1 + TPR) × (6 + 4) × CLK_PERD = 2 × 8 × 10 × (1/16 × 10^6) = 10^-3, SCL_FREQ = 10^3 Hz = 100 Kbps).

18. The subroutine T2C1_Wait_Done( ) starts at line 37. This subroutine is defined as a static subroutine, and this means that this is a class level or global subroutine and can be