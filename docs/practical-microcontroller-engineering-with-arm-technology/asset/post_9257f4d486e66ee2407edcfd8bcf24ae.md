
![](img/29c1e26d256d271a32813b5132218e81_472_0.png)

Table 7.1 PMC6 Bit Encoding (1..2, 3 ... 9 14 0001, 0010, 0011, ... 1001, 1110

Table 7.1 PMC0 Bit Encoding (1..2, 3 ... 9 14 0001, 0010, 0011, ... 1001, 1110

Figure 7.2. The illustration for GPIOAFSEL and GPIOCTL registers.

GPIO Port A are set to 1. This means that both pins 0 and 6 in the GPIO Port A should work as alternate function pins to connect to the special peripherals to provide special functions. For bit 0 in the GPIOAFSEL register, the alternate function can be determined by the PMC0 (lowest 4 bits) in the GPIOCTL register, which is shown in Table 7.1. If PMC0 in the GPIOCTL register is 1 (0001), this means that the PA0 should work as a receiving pin for the UART0 (Table 7.1). However, for bit 6 in the GPIOAFSEL register, if the PMC6 (bits 24~27) in the GPIOCTL register is 5 (0101), the PA6 pin should work as M1PWM2 pin to connect to PWM peripheral to provide a pulse width modulation output.

As we discussed in Section 2.6.3.4 in Chapter 2, each GPIO Port (Ports A~F) contains a set of GPIO Registers, and each register can be accessed by using an offset address combining (plus) with a base address.

## 7.3 GPIO PORT CONTROL REGISTERS

Each GPIO Port or block contains a set of control registers and these registers can be categorized into seven groups as we discussed in Section 2.6.3.3 in Chapter 2. These registers include:

- 1. Port Control—GPIOCTL register: Used to select the operational mode for the selected GPIO port, either GPIO mode or Peripheral mode, via a multiplexing selector MUX.
- 2. Commit Control—GPIOLOCK and GPIOCR registers: Used to enable or disable other four registers' operational bits. In other words, the GPIOCR register is to control the transferring ability of each bit on other four registers. The GPIOLOCK register is used to lock (disable) or unlock (enable) the GPIOCR register.
- 3. Mode Control—The GPIOAFSEL register works together with GPIOCTL register to determine the selected GPIO port mode. Another two registers, GPIOADCTL and GPIODMACTL, are used to set up either the ADC mode or DMA mode for the selected GPIO port.
- 4. Data Control—GPIODATA and GPIODIR registers: Used to control the data modification ability and data transfer direction.
- 5. Interrupt Control: Seven registers are used to determine all interrupt properties for the selected GPIO port or bits, such as interrupt triggering method, edges or levels, interrupt enabled or disabled, interrupt masking, interrupt status, and interrupt clear function.
- 6. Pad Control: Enable software to configure the GPIO pads based on the application requirements. The pad control includes nine registers. These registers control drive strength, open-drain configuration, pull-up and pull-down resistors, slew-rate control, and digital input enable for each GPIO.
- 7. Identification Registers: These registers configured at reset enable software to detect and identify the module as a GPIO block. The identification registers include 12 related registers.

The most popular registers are those registers listed in groups 1~5 above. Most of the time, not all registers should be used and some registers may never be touched since their default setup values are good for most applications.

Table 7.2 lists some of the most often used GPIO control registers and their addresses in the memory map used in the TM4C123GH6PM MCU system. All interrupt-related registers for each GPIO Port are not shown in this table since we will discuss these registers in more detail in Chapter 5.

In Table 7.2 the system control register SYSCTL_RCGC2_R has only 6 valid bits (bits 0~5) used for 6 GPIO Ports, Ports A ~ F, with each bit corresponding to one port. Also all 8 bits for all GPIO Commit Registers, GPIO_PORTx_CR_R, are set to 1 to enable all modifications to take effect immediately for other four registers, GPIO_AFSEL, GPIOPUR, GPIOPDR, and GPIOODEN. Most values in this table are default values after a system reset operation.

### 7.3.1 GPIO Port Initialization and Configuration

We have provided detailed discussions about the GPIO Port initialization procedures in Section 2.6.3.4 in Chapter 2. Some important initialization steps include the following:

- 1. Set up a connection between the system clock and the specific GPIO Port to enable the clock to drive the port by setting the appropriate bits in the GPIO Run Mode Clock Gating Control (RCGCGPIO) register or RCGC2 register.
- 2. Set up the direction for each pin on the GPIO port by programming the GPIODIR register.
- 3. Optionally, you can configure the GPIOAFSEL register to program each bit as a GPIO Mode or Alternate Mode.
- 4. Enable GPIO pins as digital I/Os by setting the appropriate DEN bit in the GPIODEN register. Since all GPIO pins are tri-state status after a reset, this step is necessary. To enable GPIO pins to their analog function, set the GPIOAMSEL bit in the GPIOAMSEL register.
- 5. Optionally, you can set up the drive strength for each pin through the GPIODR2R, GPIODR4R, or GPIODR8R registers. This step is optional since the default drive strength is 2-mA.
- 6. Optionally, you can configure each pad in the port to have pull-up, pull-down, or open drain function through the GPIOPUR, GPIOPDR, or GPIOODR register. Slew rate may also be configured, if needed, through the GPIOSLR register.
- 7. Optionally, you can configure the GPIO IS, GPIO IBE, GPIO IEV, and GPIO IM registers to set up the type, event, and mask of the interrupts for each port if interrupts are used for the port. This step is optional and unnecessary until interrupts are utilized for a specific GPIO port.
- 8. Optionally, you can lock the configurations of the NMI and JTAG/SWD pins on the GPIO port pins by setting the LOCK bits in the GPIOLOCK register.

Table 7.2. Some popular GPIO Port registers in APB bus aperture.

| GPIO Register | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 | Address |
|---|---|---|---|---|---|---|---|---|---|
| SYSCTL_RCGC2_R | - | - | GPIOF | GPIOE | GPIOD | GPIOC | GPIOB | GPIOA | $400FE108 |
| GPIO_PORTA_DATA_R | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | $40043FC |
| GPIO_PORTA_DIR_R | DIR | DIR | DIR | DIR | DIR | DIR | DIR | DIR | $4004400 |
| GPIO_PORTA_AFSEL_R | SEL | SEL | SEL | SEL | SEL | SEL | SEL | SEL | $4004420 |
| GPIO_PORTA_PUR_R | PUE | PUE | PUE | PUE | PUE | PUE | PUE | PUE | $4004510 |
| GPIO_PORTA_PDR_R | DEN | DEN | DEN | DEN | DEN | DEN | DEN | DEN | $400451C |
| GPIO_PORTA_CTL_R | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | $4004524 |
| GPIO_PORTA_AMSEL_R | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | $4004528 |
| GPIO_PORTA_PCTL_R | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | $40045FC |
| GPIO_PORTB_DATA_R | DIR | DIR | DIR | DIR | DIR | DIR | DIR | DIR | $4005400 |
| GPIO_PORTB_DIR_R | DIR | DIR | DIR | DIR | DIR | DIR | DIR | DIR | $4005400 |
| GPIO_PORTB_AFSEL_R | SEL | SEL | SEL | SEL | SEL | SEL | SEL | SEL | $4005420 |
| GPIO_PORTB_PUR_R | PUE | PUE | PUE | PUE | PUE | PUE | PUE | PUE | $4005510 |
| GPIO_PORTB_PDR_R | DEN | DEN | DEN | DEN | DEN | DEN | DEN | DEN | $400551C |
| GPIO_PORTB_CTL_R | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | $4005524 |
| GPIO_PORTB_AMSEL_R | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | $4005528 |
| GPIO_PORTB_PCTL_R | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | $40055FC |
| GPIO_PORTC_DATA_R | DIR | DIR | DIR | DIR | DIR | DIR | DIR | DIR | $4006400 |
| GPIO_PORTC_DIR_R | DIR | DIR | DIR | DIR | DIR | DIR | DIR | DIR | $4006400 |
| GPIO_PORTC_AFSEL_R | SEL | SEL | SEL | SEL | SEL | SEL | SEL | SEL | $4006420 |
| GPIO_PORTC_PUR_R | PUE | PUE | PUE | PUE | PUE | PUE | PUE | PUE | $4006510 |
| GPIO_PORTC_PDR_R | DEN | DEN | DEN | DEN | DEN | DEN | DEN | DEN | $400651C |
| GPIO_PORTC_CTL_R | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | $4006524 |
| GPIO_PORTC_AMSEL_R | AMSEL | AMSEL | AMSEL | AMSEL | JTAG | JTAG | JTAG | JTAG | $4006528 |
| GPIO_PORTC_PCTL_R | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | $40065FC |
| GPIO_PORTD_DATA_R | DIR | DIR | DIR | DIR | DIR | DIR | DIR | DIR | $4007400 |
| GPIO_PORTD_DIR_R | DIR | DIR | DIR | DIR | DIR | DIR | DIR | DIR | $4007400 |
| GPIO_PORTD_AFSEL_R | SEL | SEL | SEL | SEL | SEL | SEL | SEL | SEL | $4007420 |
| GPIO_PORTD_PUR_R | PUE | PUE | PUE | PUE | PUE | PUE | PUE | PUE | $4007510 |
| GPIO_PORTD_PDR_R | DEN | DEN | DEN | DEN | DEN | DEN | DEN | DEN | $400751C |
| GPIO_PORTD_CTL_R | CR | 1 | 1 | 1 | 1 | 1 | 1 | DEN | $4005524 |
| GPIO_PORTD_AMSEL_R | 0 | 0 | AMSEL | AMSEL | AMSEL | AMSEL | AMSEL | AMSEL | $4007528 |
| GPIO_PORTD_PCTL_R | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | $40075FC |
| GPIO_PORTE_DATA_R | DIR | DIR | DIR | DIR | DIR | DIR | DIR | DIR | $4002400 |
| GPIO_PORTE_DIR_R | SEL | SEL | SEL | SEL | SEL | SEL | SEL | SEL | $4002420 |
| GPIO_PORTE_AFSEL_R | PUE | PUE | PUE | PUE | PUE | PUE | PUE | PUE | $4002510 |
| GPIO_PORTE_PUR_R | DEN | DEN | DEN | DEN | DEN | DEN | DEN | DEN | $400251C |
| GPIO_PORTE_PDR_R | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | $4002524 |
| GPIO_PORTE_CTL_R | AMSEL | AMSEL | AMSEL | AMSEL | AMSEL | AMSEL | AMSEL | AMSEL | $4002528 |
| GPIO_PORTE_AMSEL_R | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | $40025FC |
| GPIO_PORTE_PCTL_R | DIR | DIR | DIR | DIR | DIR | DIR | DIR | DIR | $40025FC |
| GPIO_PORTF_DATA_R | SEL | SEL | SEL | SEL | SEL | SEL | SEL | SEL | $40025FC |
| GPIO_PORTF_DIR_R | PUE | PUE | PUE | PUE | PUE | PUE | PUE | PUE | $40025FC |
| GPIO_PORTF_AFSEL_R | DEN | DEN | DEN | DEN | DEN | DEN | DEN | DEN | $40025FC |
| GPIO_PORTF_PUR_R | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | $40025FC |
| GPIO_PORTF_PDR_R | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | $40025FC |
| GPIO_PORTF_CTL_R | AMSEL | AMSEL | AMSEL | AMSEL | AMSEL | AMSEL | AMSEL | AMSEL | $40025FC |
| GPIO_PORTF_AMSEL_R | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | $40025FC |

After a system reset, all GPIO pins are configured to be undriven or tri-state with the following values in four registers: GPIOAFSEL = 0, GPIODEN = 0, GPIOPDR = 0, and GPIOPUR = 0, except for some pins shown in Table 2.8. This table shows special consideration GPIO pins, and these pins may be programmed to a non-GPIO function or may have special commit controls out of reset.
