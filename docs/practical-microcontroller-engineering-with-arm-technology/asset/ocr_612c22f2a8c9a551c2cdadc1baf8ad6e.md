![](bbox=[0.23, 0.09, 0.78, 0.41])

Figure 8.19. The functional block diagram of 74VHCT595 shift register.

The OE pin is connected to the ground to enable 8 latched outputs to be directly transferred to the output pins (refer to Figure 8.18).

# 8.3.5.3 The LCD Module TC1602A and LCD Controller SPLC780

The TC1602A LCD Module contains a LCD Controller SPLC780, which is a dot-matrix liquid crystal display (LCD) controller and driver to control and display alphanumeric characters, Japanese kana characters, and symbols in a 16x2 LCD device. It can be configured to drive a dot-matrix liquid crystal display under the control of a 4- or 8-bit microprocessor. Since all the functions such as display RAM, character generator, and liquid crystal driver, required for driving a dot-matrix liquid crystal display, are internally provided on one chip, a minimal system can be interfaced with this controller/driver.

In the TM4C123GH6PM MCU system, the SPLC780 is configured to interface with the MCU with 4-bit style; therefore we will concentrate on this style in our following discussions.

An internal structure block diagram of the SPLC780 is shown in Figure 8.20. The SPLC780 provides a full controllability to the LCD. Some most important and popular components with the associated controlling and interfacing abilities to the LCD are listed below:

+   • Instruction Register (IR) and Data Register (DR). The SPLC780 has two 8-bit registers, an instruction register (IR) and a data register (DR). The IR stores instruction codes, such as display clear and cursor shift, and address information for display data RAM (DDRAM) and character generator RAM (CGRAM). The IR can only be written from the MPU. The DR temporarily stores data to be written into DDRAM or CGRAM and temporarily stores data to be read from DDRAM or CGRAM. Data written into the DR from the MPU is automatically written