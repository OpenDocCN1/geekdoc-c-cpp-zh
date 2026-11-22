
## Table 2.7. Some popular GPIO Port A registers in APB bus aperture.

| GPIO Register | Base Address | Offset | Full Address | SW Symbolic Definition |
| :--- | :--- | :--- | :--- | :--- |
| GPIO Port A Data Register | 0x4000.4000 | 0x000 | 0x4000.4000 | GPIO_PORTA_DATA_R |
| GPIO Port A Direction Register | 0x4000.4000 | 0x400 | 0x4000.4400 | GPIO_PORTA_DIR_R |
| GPIO Port A AFSEL Register | 0x4000.4000 | 0x420 | 0x4000.4420 | GPIO_PORTA_AFSEL_R |
| GPIO Port A IS Register | 0x4000.4000 | 0x404 | 0x4000.4404 | GPIO_PORTA_IS_R |
| GPIO Port A ODR Register | 0x4000.4000 | 0x50C | 0x4000.450C | GPIO_PORTA_ODR_R |
| GPIO Port A PUR Register | 0x4000.4000 | 0x510 | 0x4000.4510 | GPIO_PORTA_PUR_R |
| GPIO Port A PDR Register | 0x4000.4000 | 0x514 | 0x4000.4514 | GPIO_PORTA_PDR_R |
| GPIO Port A DEN Register | 0x4000.4000 | 0x51C | 0x4000.451C | GPIO_PORTA_DEN_R |
| GPIO Port A LOCK Register | 0x4000.4000 | 0x520 | 0x4000.4520 | GPIO_PORTA_LOCK_R |
| GPIO Port A CR Register | 0x4000.4000 | 0x524 | 0x4000.4524 | GPIO_PORTA_CR_R |

For example, the Port A in the APB bus aperture has a base address 0x4000.4000. Its corresponding registers have different associate offset addresses. Table 2.7 shows a relationship between the base address, offset address and full address for some Port A registers.

In Table 2.7, the symbolic definition of each related register in the last column is used for programming purpose. Users can use these definitions in their program to access each register.

To initialize and configure a specific GPIO Port, the following additional system control registers should be used:

- GPIO High-Performance Bus Control (GPIOHBCTL) Register. As we mentioned, GPIO can be accessed by two kinds of bus apertures, APB or AHB. These two bus apertures are mutually exclusive, which means that at any time, only one bus aperture can be used to access the desired GPIO port. The bus aperture used for each GPIO Port is under the control of the associate bit in the GPIO High-Performance Bus Control (GPIOHBCTL) Register, which is a 32-bit register. In the lowest six bits, bits 5-0, of this register, each bit is used to control one GPIO Port, Ports A-F, with the following accessed bus aperture:
  - Bit Value 0: The Advanced Peripheral Bus (APB) is used for the mapped GPIO Port.
  - 1: The Advanced High-Performance Bus (AHB) is used for the GPIO Port.

After a system reset, all these six bits are reset to 0, which means that all ports use an APB bus aperture after a system reset. Optionally you can configure and set up the associate bits in the GPIOHBCTL register to select the accessing bus aperture for the specific GPIO Port. This step is optional since all ports use the APB bus aperture after a system reset.

- GPIO Run Mode Clock Gating Control (RCGCGPIO) Register. This register is used to control the connection between the system clock and the desired GPIO Port. All GPIO Ports must have a clock as a timing base to work properly. Similarly the GPIOHBCTL register, each bit of the lowest six bits in this register is mapped to one of six GPIO Ports, from A to F.
  - Bit Value 0: The mapped GPIO Port is disabled and no clock is provided.
  - 1: The mapped GPIO Port is enabled and a clock is provided.

After a system reset, all these six bits are reset to 0, which means that all ports are disabled and no clock is connected after a system reset.

Refer to Section 4.5.7.22.1 in Chapter 4 to get more details about these registers.

Now let's start the initialization and configuration process for a specific GPIO Port.

Perform the following operations to initialize and configure a specific GPIO Port:

- 1. Set up a connection between the system clock and the specific GPIO Port to enable the clock to drive the port by setting the appropriate bits in the GPIO Run Mode Clock Gating Control (RCGCGPIO) Register.

- 2. Set up the direction for each pin on the GPIO port by programming the GPIODIR register.

  | Bit Value | Description |
  | --- | --- |
  | 0 | The pin works as an Input pin. |
  | 1 | The pin works as an Output pin. |

- 3. Optionally you can configure the GPIOAFSEL register to program each bit as a GPIO Mode or Alternate Mode. This step is optional since most ports work in the GPIO Mode after a system reset. If an alternate pin is chosen for a bit, then the PMCx field must be programmed in the GPIOPCTL register for the specific peripheral function. There are also two registers, GPIOADCTL and GPIODMACTL, which can be used to program a GPIO pin as an ADC or μDMA trigger, respectively.

- 4. Enable GPIO pins as digital I/Os by setting the appropriate DEN bit in the GPIODEN register. Since all GPIO pins are tri-state status after a reset, this step is necessary. To enable GPIO pins to their analog function, set the GPIOAMSEL bit in the GPIOAMSEL register.

- 5. Optionally, you can set up the drive strength for each pin through the GPIODR2R, GPIODR4R, or GPIODR8R registers. This step is optional since the default drive strength is 2 mA.

- 6. Optionally, you can configure each pad in the port to have pull-up, pull-down, or open drain function through the GPIOPUR, GPIOPDR, or GPIOODR register. Slew rate may also be configured, if needed, through the GPIOSLR register.

- 7. Optionally, you can configure the GPIOIS, GPIOIBE, GPIOEV, and GPIOIM registers to set up the type, event, and mask of the interrupts for each pin if interrupts are used for the port. This step is optional and unnecessary until interrupts are utilized for a specific GPIO port.

- 8. Optionally, you can lock the configurations of the NMI and JTAG/SWD pins on the GPIO port pins by setting the LOCK bits in the GPIOLOCK register.

It can be found from the initialization and configuration process for a specific GPIO Port shown above that only three steps, steps 1, 2, and 4, are necessary to be done to configure a GPIO Port by the user, and all other steps are optional.

After a system reset, all GPIO pins are configured to be undriven or tri-state with the following values in four registers: GPIOAFSEL = 0, GPIODEN = 0, GPIOPDR = 0, and GPIOPUR = 0, except for the pins shown in Table 2.8. This table shows special consideration GPIO pins, and these pins may be programmed to a non-GPIO function or may have special commit controls out of reset.

Since some GPIO Ports controls are related to several system controls, let's take a closer look at these controls in the next section.

## 2.6.4 TM4C123GH6PM Microcontroller System Controls

The TM4C123GH6PM MCU provides a system control used to configure and manage the overall operation of the devices and provides necessary control information about the device.

## Table 2.8. GPIO pins with special considerations. (Reprinted with the permission of the Texas Instruments Incorporated.)

| GPIO Pins | Default Reset State | GPIOAFSEL | GPIODEN | GPIOPDR | GPIOPUR | GPIOPCTL | GPIOCR |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| PA[1:0] | UART0 | 0 | 0 | 0 | 0 | 0x1 | 1 |
| PA[5:2] | SSI0 | 0 | 0 | 0 | 0 | 0x2 | 1 |
| PB[3:2] | I2C0 | 0 | 0 | 0 | 0 | 0x3 | 1 |
| PC[3:0] | JTAG/SWD | 1 | 1 | 0 | 1 | 0x1 | 0 |
| PD[7] | GPIO<sup>a</sup> | 0 | 0 | 0 | 0 | 0x0 | 0 |
| PF[0] | GPIO<sup>a</sup> | 0 | 0 | 0 | 0 | 0x0 | 0 |

*This pin is configured as a GPIO by default but is locked and can only be reprogrammed by unlocking the pin in the GPIOLOCK register and uncommitting it by setting the GPIOCR register.

These system controls and configurations include the device identification, reset control, Non-Maskable Interrupts (NMI) operations, power control, clock control, and other controls.

The system control is composed of a group of control registers and most of these registers are read-only registers. Their mapping addresses are located in the Internal ROM space in the on-chip memory. To access these registers in the internal ROM space, a set of special API functions (located in the Tiva™ Peripheral Driver Library and Boot Loader) are defined and used in the TM4C123GH6PM MCU system.

The main system control functions included in the TM4C123GH6PM MCU are:

- Device Identification
- Reset Control
- Non-Maskable Interrupt Control
- Clock Control
- Other System Controls
- System Initialization and Configuration

Let's discuss these functions one by one in the following sections.

### 2.6.4.1 Device Identification

Two 32-bit read-only registers, Device Identification 0 (DID0) and Device Identification 1 (DID1), are used to provide identification information for the MCU chip used in the system. The information includes the version, part number, package, and temperature range of the used MCU.

The DID0 register is used to identify the version of the microcontroller (MCU). Each MCU can be uniquely identified by the combined values of the CLASS field in the DID0 register and the PARTNO field in the DID1 register. The DID1 register is used to identify the device family, part number, temperature range, pin count, and package type.

Some other system information including the EEPROM memory and peripherals used in the MCU can be identified by using EEPROM Peripheral Present (PPEEPROM) Register and some Peripheral Present Registers, such as General-Purpose Input/Output Peripheral Present (PPGPIO) Register, Watchdog Timer Peripheral Present (PPWD) Register, and GPTM Peripheral Properties (GPTMPP) Register.
