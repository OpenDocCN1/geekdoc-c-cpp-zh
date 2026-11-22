
- Place the int main(void) to start our main program and put a starting brace under this main function to begin our main program.

- Declare a uint32_t local variable ui32Input and a bool variable res to receive and hold the returning values for calling some GPIO API functions later.

- Use the system control API function SysCtlClockSet() to setup the clock for our project with the following arguments:
  - SYSCTL_SYSDIV_10|SYSCTL_USE_PLL|SYSCTL_XTAL_16MHZ|SYSCTL_OSC_MAIN

- Use the Direct Register Access model instruction to setup the RCGC2 to enable the GPIO PORTB, PORTC and PORTD:
  - SYSCTL_RCGC2_R = SYSCTL_RCGC2_GPIOB|SYSCTL_RCGC2_GPIOC|SYSCTL_RCGC2_GPIOD;

- Use Software Driver model API function GPIOPinTypeGPIOOutput() with arguments GPIO_PORTB_BASE, GPIO_PIN_0 to set PB0 as an output pin.

- Use Software Driver model API function GPIOPinTypeGPIOOutput() with arguments GPIO_PORTC_BASE, GPIO_PIN_4 to set PC4 as an output pin.

- Use Software Driver model API function GPIOPinTypeGPIOInput() with arguments GPIO_PORTB_BASE, GPIO_PIN_3 to set PD3 as an input pin.

- Use the system control API functions SysCtlPeripheralReady(SYSCTL_PERIPH_GPIOB), SysCtlPeripheralReady(SYSCTL_PERIPH_GPIOC), SysCtlPeripheralReady(SYSCTL_PERIPH_GPIOD) to check whether three ports are ready to be accessed. These three functions can be ORed together and the returned value should be assigned to the Boolean variable res.

- Use an if() statement to check whether the returning value res is True or False.

- If the returned res is True, which means that Port B, Port C and Port D are ready, an infinite while(1) loop will be used to continuously sending HIGH or LOW to turn LED PB0 ON or OFF in the EduBASE Trainer via PB0. Also a 400-Hz signal is sent to the speaker in the EduBASE Trainer via PC4.

- Inside the while() loop, get the input value from the PD3 pin that is connected to the DIP switch SW1 by using the instruction ui32Input = GPIOPinRead(GPIO_PORTD_BASE, GPIO_PIN_3); In fact, this instruction is used to get all 8 bits (pins) values in the PORTD.

- In order to check whether the PD3 pin is HIGH, which means that the DIP-SW1 is pressed, an if() statement is used with a condition ((ui32Input & 0x8) == 0x8). Bit 3 in the PORTD (P3) is 00001000B = 0x8; therefore a 0x8 is ANDed with the ui32Input to check if the PD3 is 1 (HIGH).

- If the PD3 is 1, a GPIO API function GPIOPinWrite(GPIO_PORTB_BASE, GPIO_PIN_0, 0x1); is called to set PB0 to 1 to turn ON the LED PB0 in the EduBASE Trainer.

- Also another GPIO function GPIOPinWrite(GPIO_PORTC_BASE, GPIO_PIN_4, 0x10); is called to set PC4 to 1 to send a HIGH during the first half-cycle of 400-Hz signal to the speaker in the EduBASE Trainer.

- A system control API function SysCtlDelay(50000); is called to delay the program about 1.25 ms to keep the LED PB0 ON for a while and provides a half-cycle time (1.25 ms) for a 400-Hz signal sent to the speaker.

- Then the same GPIO API function GPIOPinWrite(GPIO_PORTB_BASE, GPIO_PIN_0, 0x0); is called again to reset PB0 to 0 to turn OFF the LED PB0.

- Also another GPIO function GPIOPinWrite(GPIO_PORTC_BASE, GPIO_PIN_4, 0x0); is called to reset PC4 to 0 to send a LOW during the first half-cycle of 400 Hz signal to the speaker in the EduBASE Trainer.

- A system control API function SysCtlDelay(50000); is called to delay the program about 1.25 ms to keep the LED PB0 OFF for a while and provides another half-cycle time (1.25 ms) for a 400-Hz signal sent to the speaker.

- Some necessary ending braces should be added to finish the while() loop, the if() statement, and the main program.

## 4.3.5 Setup of the Include Path and Linking of the Static Library

Now you need to include the system header files by adding the include path and link the static TivaWare Peripheral Driver Library by adding that library into the project.

Refer to Section 4.5.7.3.3.4 to add this include path into the project. Perform the following operations to link this library with our project:

- In the Project pane, expand the Target folder and right click on the Source Group 1 folder and select Add Existing Files to Group > Source Group 1.
- Browse to find the library, the TivaWare™ Peripheral Driver Library, which is located at C:\ti\TivaWare_C_Series-2.0.1.11577\driverlib\rvmdk in your host computer and the library is driverlib.lib.
- Select this library by clicking on it and click on the Add button to add it into your project.

Now you can compile your program by going to Project>Build target menu item. However, before you can download your program into the flash memory in the EVB, make sure that the debugger you are using is the Stellaris ICDI. You can do this checking as follows:

- Go to the Project > Options for Target 'Target 1' menu item to open the Options wizard.
- On the opened Options wizard, click on the Debug tab.
- Make sure that the debugger shown in the Use: box is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

## 4.3.6 Demonstrate Your Program

Perform the following operations to run your program and check the running results:

- Go to the Flash>Download menu item to download your program into the flash ROM.
- Go to the Debug>Start/Stop Debug Session to begin debugging your program. Click on the OK button on the 32KB memory size limitation message box to continue.
- Then go to Debug>Run menu item to run your program.

As the project runs, the LED PB0 will be ON when you slide the DIP-SW1 to the ON position or press the SW2 position switch. Also a 400-Hz signal is sent to the speaker during the SW2 switch is pressed or DIP-SW1 is kept in the ON position. The LED PB0 will stop flashing when you slide the DIP-SW1 back to OFF position, and no signal is sent to the speaker.

Based on these results, try to answer the following questions:

- Can you modify your codes to control any other LED, such as PB1~PB3, by checking the other DIP switches, such as DIP-SW2~DIP-SW4 in the EduBASE Trainer?
- Can you modify your codes to send to the speaker with other frequency?
- What did you learn from this project?

## 4.4 Lab4_4

### 4.4.1 Goal

This project is to build a C code program to access and control all four LEDs with all DIP switches combined with different sound outputs driven by the speaker in the EduBASE Trainer. Refer to Figure 4.39 to get more details about the hardware configuration for some popular peripherals installed in the EduBASE Trainer. In this lab, we try to build this project with the Direct Register Access (DRA) programming model.

### 4.4.2 Data Assignment

It can be found from Figure 4.39 that four DIP switches, sw1 ~ sw4, are connected to four pins in the Port D, PD3 ~ PD0 and four LEDs, PB0 ~ PB3, are connected to four pins in the Port B, PB0 ~ PB3 in the GPIO Ports in the TM4C123GXL EVB. Also the PC4 pin is connected to a speaker via pin 4 in the J4 in the TM4C123GXL EVB. To enable and set the clock for these three GPIO Ports (Ports B~D), the following data and registers should be used:

- Bits 1, 2, and 3 in the RCGC2 register should be set to 1 to enable Port B, Port C, and Port D (refer to Figure 4.28).
- Four bits, bits 0~3, in the Port D Direction register should be reset to 0 to enable PD0 ~ PD3 to work as input pins, and four bits, bits 0~3, in the Port B Direction register should be set to 1 to enable PB0 ~ PB3 to work as output pins.
- Bit 4 in the Port C Direction register should be set to 1 to enable PC4 to work as an output pin.

The project is designed to perform the following functions:

- The main oscillator crystal of 16 MHz is used as the clock source to input the PLL clock generator to create a 400 MHz output. Then a software divider 10 is used to get a 40 MHz system clock from the output of the PLL with a default divided-by-2 divider. Therefore the clock cycle for this 40 MHz clock is 0.025 µs.

- When the different DIP switch is pressed, the related LED will be ON and a related sound with certain frequency is sent to the speaker in the EduBASE Trainer. The relationship between each switch and related sound is:

- If DIP-SW1 is pressed: A 400 Hz signal is sent to the speaker.
- If DIP-SW1 and SW2 are pressed: A 600 Hz signal is sent to speaker.
- If DIP-SW1, SW2, and SW3 are pressed: An 800 Hz signal is sent to the speaker.
- If all four DIP switches are pressed: A 1000 Hz signal is sent to speaker.
- If DIP-SW2, SW3, and SW4 are pressed: A 1200 Hz signal is sent to the speaker.
- If DIP-SW2 and SW3 are pressed: A 1400 Hz signal is sent to speaker.
- For all other combinations of the DIP switches, a 200 Hz signal is sent to the speaker.

The sound signal is sent out with a square waveform, half-cycle is HIGH, and another half-cycle is LOW. Therefore we need to send a HIGH signal with half-cycle time and send a LOW with another half-cycle to the speaker. The half-cycle time of the sound signal for each frequency can be calculated in this way:

- Determine the whole cycle time by dividing the desired frequency by 1.
- Divide the half cycle time by the system clock cycle time to get the delay time count.
- Use this delay time count to call related subroutine to send that signal with that frequency.
