
The identification process is to check the associate bit on each register related to a certain peripheral device. A value of 1 in that bit indicated that the related peripheral is presented in the system. Otherwise the selected peripheral is not presented in the system if a 0 appears in that bit in the register.

The mapping addresses of all these registers are located in the Internal ROM memory space starting at 0x400F.E000.

When implementing these registers to perform the identification process for MCU and peripherals with software, some predefined API functions can be called to access or read these registers. These API functions are packaged or integrated in the TivaWare™ Peripheral Driver Library. For example, to identify or check whether a specified peripheral is presented or used in the system, the following API function can be used:

```
ROM_SysCtlPeripheralPresent (uint32_t ui32Peripheral)
```

All of these functions should be prefixed with a keyword ROM since this function will access a mapped register in the internal ROM space. Note that the running speed of this instruction can also be faster by using this prefix. The unique argument ui32Peripheral is the desired peripheral to be identified in the system. All peripherals used in the TM4C123GH6PM MCU have been predefined by using a set of symbolic names. Some popular peripherals' names are:

- SYSCTL_PERIPH_GPIOA
- SYSCTL_PERIPH_MPU
- SYSCTL_PERIPH_ADC0
- SYSCTL_PERIPH_CAN1
- SYSCTL_PERIPH_PWM
- SYSCTL_PERIPH_UART0

The returned value of calling this function is a Boolean value. A True indicated that the desired peripheral is presented in the system. Otherwise a returned False means that the desired peripheral is not used in the system.

Similarly, you can check in the identified peripheral is ready to work or you can power-on, or even enable, the peripheral using the following API functions:

- ROM_SysCtlPeripheralReady (uint32_t ui32Peripheral)
- ROM_SysCtlPeripheralPowerOn (uint32_t ui32Peripheral)
- ROM_SysCtlPeripheralEnable (uint32_t ui32Peripheral)

There is a table at the beginning of the Internal ROM space, which points to the entry point of each API function that is provided in the Peripheral Driver Library. The main table is located at 0x0100.0010, which is just right after the User Codes area in the flash ROM space.

## 2.6.4.2 Reset Control

TM4C123GH6PM MCU provides six reset sources and most of them belong to internal reset sources. These reset sources include:

- 1. The Power-On Reset (POR)
- 2. The External Reset via pin RST
- 3. The Brown-Out Detection Reset (BOR)
- 4. The Software Reset
- 5. The Watchdog Timer Reset
- 6. The MOSC Failure Reset

Table 2.9. Reset source and bit number in RESC.

| Bit Number | Reset Source | Bit Value |
| :--- | :--- | :--- |
| 16 | MOSC Failure (MOSCFAIL) | 1—Occurred, 0—Inactive |
| 5 | Watchdog Timer 1 (WDT1) | 1—Occurred, 0—Inactive |
| 4 | Software Reset (SW) | 1—Occurred, 0—Inactive |
| 3 | Watchdog Timer 0 (WDT0) | 1—Occurred, 0—Inactive |
| 2 | Brown-Out Detection Reset (BOR) | 1—Occurred, 0—Inactive |
| 1 | Power-On Reset (POR) | 1—Occurred, 0—Inactive |
| 0 | External Reset (EXT) | 1—Occurred, 0—Inactive |

Except for the power-on reset, all other resets belong to error-triggered resets because of something wrong in the system, including the microcontroller core or other devices. If an error-triggering reset occurred, the reset source can be identified and recorded in the Reset Cause (RESC) Register. Although the RESC is a 32-bit register, only seven bits are used in that register to record the reset source, one bit for one reset source. Table 2.9 shows the relationship between each bit and each related reset source. A value of 1 in a certain bit indicated that the corresponding reset has occurred.

After a reset occurred, the user can direct the microcontroller core to execute the Boot Loader stored in the Internal ROM space or the user's application in the Flash ROM memory by using any GPIO signal as configured in the Boot Configuration (BOOTCFG) Register.

Almost all resets will trigger the microcontroller core to perform similar jobs in the following sequence:

- 1. Waiting for the reset to be exited or released.
- 2. Load PC and SP registers with the initial program count and initial stack pointer, and begin to execute the instruction starting from the current PC's content.

### 2.6.4.2.1 The Power-On Reset

After the system is power-on, a system Power-On Reset (POR) is generated. An internal POR circuit will monitor the power supply voltage (VDD) and generates a reset signal to all the internal logic including JTAG when the power supply ramp reaches a threshold value (VDD_POR). The POK means Power-OK (POK). The internal POR is only active on the initial power-up of the microcontroller or when the microcontroller wakes from hibernation mode.

Regularly, the microcontroller must be operating within the specified operating voltage ranges, such as 2.7–2.9 V, when the on-chip power-on reset pulse is complete. For applications that require the use of an external reset signal to hold the microcontroller in reset longer than the internal POR, the external reset source, RST input, can be used.

The internal POR monitor circuit is used to keep the analog circuitry in reset until the voltage supply for analog circuits (VDDA) has reached the correct range for the analog circuitry to begin operating. The POK monitor is used to keep the digital circuitry in reset until the VDDA power supply is at an acceptable operational level.

### 2.6.4.2.2 The External Reset

An external reset can be triggered by the RST pin via external circuits or reset sources. This pin should be connected to the power supply via a pull-up resistor if it is not used. The external reset source resets the microcontroller including the core and all on-chip peripherals.

In general, the external reset pin should be connected to several important and high-level priority peripheral circuits. The main purpose of using this external reset is to force the entire system to reset as soon as some error or bug occurred in those high-level peripheral circuits in an application. The emergency level is higher compared with those internal reset sources.

In order to reduce noise effects, a low-pass R-C filter could be connected to the RST pin to make external reset sources more reliable.

### 2.6.4.2.3 The Brown-Out Reset (BOR)

In the TM4C123GH6PM MCU system, a Brown-Out detection circuit is provided to monitor and check the operational power supply voltage levels. A Brown-Out reset can be triggered if the voltage level is below the threshold values, either VBORITH (2.93V) or VBORITH (2.83V).

The application can identify a BOR source by checking the Reset Cause (RESC) register, exactly the value on bit 2 in the RESC register (Table 2.9). The BOR sources can also be programmed to generate an interrupt by clearing the BOR0 or BOR1 bit in the Power-On and Brown-Out Reset Control (PBORCTL) Register.

Although PBORCTL is a 32-bit register, only two bits, bit 2 and bit 1, are used for checking the BOR sources in this register. Table 2.10 shows the functions of these two bits and their source to trigger either an interrupt or a reset action.

### 2.6.4.2.4 The Software Reset

Similar to those internal and external reset sources, the software can also trigger a reset action to a microcontroller core, each individual peripheral or even entire system. One needs to use two bits in the Application Interrupt and Reset Control (APINT) register and specific peripheral reset registers to perform the related resetting jobs via software:

- To reset the microcontroller core only, one needs to set the VECTRESET bit (bit 0) to 1 in the APINT Register. This register can only be accessed from the privileged mode.
- To reset the entire microcontroller system including the core via software, one needs to set the SYSRESETREQ bit (bit 2) to 1 in the APINT Register.

| Bit Number | Reset Source | Bit Value |
| :--- | :--- | :--- |
| 2 | BOR0 | 0: The BOR0 source creates an interrupt to be generated in the interrupt controller NVIC |
| | | 1: The BOR0 source creates a reset to the MCU |
| 1 | BOR1 | 0: The BOR1 source creates an interrupt to be generated in the interrupt controller NVIC |
| | | 1: The BOR1 source creates a reset to the MCU |
