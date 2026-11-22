
structure type and furthermore defined all similar peripherals as the structure pointers. All popular peripherals used in the TM4C123GH6PM MCU system, including the Watchdog, GPIO Ports, CAN, and UART, are defined as different structure pointers. More important, all exceptions and interrupts used in the TM4C123GH6PM MCU system are defined as an IRQn_Type, and each interrupt source can be considered as a member of this IRQn_Type.

Some significant differences between this header file and the Register Driver Definition header file tm4c123gh6pm.h are:

- The TM4C123GH6PM.h header file defined a structure enum definition for all Cortex-M4 exception and interrupt sources used in the TM4C123GH6PM system. All exceptions and interrupts are numbered and covered by an IRQn_Type structure. Each interrupt is defined as an IRQn Type, such as GPIOA_IRQn, UART0_IRQn, CAN0_IRQn, and TIMER0A_IRQn. A complete definition for the IRQn Type can be found in Figure 5.16 in Section 5.4.3.2.

- The TM4C123GH6PM.h header file defined each peripheral with a structure type and structure pointer. After this definition, the users can easily access each register by using the pointer operator to simplify the coding process.

Most times, we will use the Register Driver Definitions header files tm4c123gh6pm.h to build our sample projects. However, we will use the CMSIS Cortex-M4 Peripheral Layer header file TM4C123GH6PM.h when we build our sample project CMSISInt to illustrate how to use the CMSIS Core functions to configure and handle a GPIO interrupt in Section 5.4.5.

## 5.4.1.2 The CMSIS Core Software Package (CMSISCSP)

The CMSIS Core Software Package also provides a set of NVIC macros and NVIC API functions to support users to build and develop projects based on Cortex-M4 MCU since the TM4C123GH6PM MCU used a Cortex-M4 MCU as its core. Most of these macros and functions are defined to access and configure the NVIC-related registers to assist the interrupt handling and processing in the system. These header files include:

- The core_cm4.h defined all CMSIS Core functions used to access related NVIC registers to perform interrupt configurations.

- The system_TM4C123.h defined the system initialization function SystemInit() to initialize the TM4C123GH6PM MCU.

- The startup file Startup_TM4C123.s defined all interrupt handlers used in the microcontroller TM4C123GH6PM MCU system.

Refer to Sections 5.4.3.1 and 5.4.3.3 to get more details about these header files and their implementations in our sample projects to be developed in the following sections. Now let’s start to build our sample project using the Direct Register Access (DRA) method.

## 5.4.2 Using DRA Programming Model to Handle GPIO Interrupts

Similar to all other interrupt and exception processing procedure, to accept and handle an interrupt in the TM4C123GH6PM MCU system using the DRA model, the following operations should be performed:

![](img/29c1e26d256d271a32813b5132218e81_327_0.png)

Figure 5.11. Some hardware configurations for EduBASE ARM® Trainer.

- 1. Set up and configure the interrupt for GPIO pins using seven Interrupt Control Registers.
- 2. Configure the priority level and enable the GPIO Port using NVIC-related registers.
- 3. Set up the global interrupt control using two special registers in the processor.
- 4. Connect the interrupt handler with the users' project.
- 5. Respond and process to the interrupt as it occurred, and reset the active bit for the RIS if the interrupt is triggered by an edge.

In this section we will use an example project GPIOInt to illustrate how to build a GPIO related interrupt project to access, respond, and process a interrupt triggered by a GPIO pin. The hardware we will use is the EduBASE ARM™ Trainer, and some configurations for this trainer were shown in Figure 4.39. For your convenience, we redraw this configuration in this section as shown in Figure 5.11. We will use the header file tm4c123gh6pm.h in this project.

In this project, we try to use PD3 that is connected to a position switch SW2 in the EduBASE Trainer as a level-triggered interrupt as this switch is pressed. It can be found from Figure 5.11 that the PD3 gets a LOW level as the SW2 is opened and a HIGH level if the SW2 is pressed. As this interrupt is occurred, an ISR is executed to turn on the LED PB0 installed in the EduBASE Trainer via PB0 pin in the GPIO Port B.

### 5.4.2.1 Create a New Project GPIOInt and the Header File

Refer to Sections 4.5.7.2.5.1 and 4.5.7.2.5.2 in Chapter 4 to create a new µVersion5 project named GPIOInt and add a new header file named GPIOInt.h into this project. Enter the codes shown in Figure 5.12 into this header file.

```
// GPIOInt.h - Header file for the sample project GPIOInt.c

#include <stdint.h>
#include <stdbool.h>

#define SYSCTL_RCC_XTAL_16MHZ 0x00000540 // for 16 MHz crystal
#define SYSCTL_RCC_USESYSDIV 0x00400000 // enable System Clock Divider
#define SYSCTL_SYSDIV_10 0x00400000 // system clock is osc/10
#define SYSCTL_RCGC2_GPIOB 0x00000002 // Port B Clock Gating Control
#define SYSCTL_RCGC2_GPIOD 0x00000008 // Port D Clock Gating Control
```

Figure 5.12. The project header file GPIOInt.h.

Two system header files, <stdint.h> and <stdbool.h>, are declared first to enable the compiler to know most integer and Boolean data types used in this project. Then some constants related to the system controls, such as RCGC2, RCC, and SYSDIV, are declared since we need to use them to initialize and configure system clock and enable GPIO Ports B and D.

### 5.4.2.2 Create a New C Code File GPIOInt and Add It into the Project

Refer to Section 4.5.7.2.5.3 in Chapter 4 to create a new C File named GPIOInt.c and add it into the project GPIOInt. Enter the codes shown in Figure 5.13 into this file.

```
// GPIOInt.c - Main Application File for the GPIO Interrupt Sample Project

//*****************************************************************************
#include "GPIOInt.h"
#include "inc/hw_gpio.h"

void Enable_IntPrio(void);

int R2;
// asm ("MOV R2, #0x; MSR BASEPRI, R2; CPSIE I")

int main(void)
{
    volatile int32_t i;
    // Setup clock
    SYSCTL_RCGC2_R = SYSCTL_RCGC2_XTAL_16MHZ|SYSCTL_RCGC2_USESYSDIV|SYSCTL_SYSDIV_10; // setup clock
    SYSCTL_RCGC2_R = RCC;
    GPIO_PORTB_DIR_R = 0x01; // set PB0 as an output pin
    GPIO_PORTB_DEN_R = 0x01; // enable PB0 as digital pin
    GPIO_PORTB_DATA_R = 0x00; // turn off LED PB0
    GPIO_PORTB_IS_R = 0x00; // enable PB3 as digital function
    GPIO_PORTB_IBE_R = 0x00; // enable PB3 as level-triggered Interrupt
    GPIO_PORTB_IEV_R = 0x00; // enable PB3 as falling edge Interrupt
    GPIO_PORTB_ICR_R = 0x08; // clear PB3 any prior interrupt
    GPIO_PORTB_IM_R = 0x08; // clear PB3 for any previous interrupt
    NVIC_EN0_R |= 0x08; // enable IRQ3
    NVIC_PRI0_R = 0x00000000; // NVIC<IPR0> = 0x00; or NVIC<IPR0> = 6 - 28; priority = 3
    Enable_IntPrio(); // NVIC<IPR0> = (0x00000000); enable IRQ3

    while(1) { GPIO_PORTB_DATA_R = 0x01; // wait for PD3 interrupt; enable PB0 to LOW to turn off LED
    void GPIO_Handler(void) // ISR for PD3 Interrupt
    {
    GPIO_PORTB_DATA_R = 0x01; // set PB0 to HIGH to turn on LED PB0
    }
```

Figure 5.13. The codes for the C file GPIOInt.c.

Let's have a closer look at this piece of codes to see how it works.

- In lines 4 and 5, two header files, GPIOInt.h and tm4c123gh6pm.h, are included into this file. The first is the user header file that contains all symbolic definitions for bit field values used to initialize system clock, and the second is a system header file that contains all macros or symbolic definitions for GPIO-related registers and NVIC-related registers to handle the interrupt request.

- A C-function Enable_IRQ() is defined in lines 6 and 10. An inline assembler is used to insert ARM® Cortex™-M4 assembly instructions to configure the PRIMASK and the BASEPRI registers to globally enable interrupts and reset the global priority register BASEPRI to 0 to allow any interrupt to be accepted by the processor. The MSR instruction is used to configure BASEPRI register and the CPSIE is to configure PRIMASK to unmask all interrupts. In fact, the BASEPRI is reset to 0 after a system reset operation.

- Inside the main() program, a local uint32_t integer variable RCC is declared and it is used to receive and hold the returned value from calling the clock setup operation.

- The system clock is generated and assigned to the RCC register in lines 14 and 15.

- In line 16, the system clock is passed to the GPIO Ports B and D to enable both ports to be driven by this clock. An OR operation is performed to enable both ports.

- Between lines 17 and 20, the GPIO Ports B and D are initialized and configured to make pin PB0 (0x01) as an output pin and pin PD3 (0x08) as an input pin. In line 19, an inverse of 0x8...0x8=11110111B, is used to make sure that the PD3 bit is 0.

- In lines 21 through to 25, five GPIO Interrupt Registers are used to initialize and configure pin PD3 as a HIGH-level triggered interrupt pin. Refer to Section 5.3.1 to get more details about these registers and their settings.

- In lines 26 and 27, both NVIC registers, NVIC Priority Register (NVIC_PRI0_R) and NVIC Set Enable Register (NVIC_EN0_R), are used to set the priority level and enable the entire GPIO Port D. Since the IRQ number of the GPIO Port D is 3 (refer to Table 5.10), a level 3 (0x3=011B) priority level is selected for this port. Because only 3 bits, bits 31~29, are used in the NVIC_PRI0_R (refer to Table 5.12), therefore the correct priority bits value should be 01100000000000000000000000000000B=0x60000000. All other bits are not used for this priority setting and therefore can be considered as 0. If you use the CMSIS Core macros defined for these NVIC registers in your codes (see Table 5.5), you can use the code: NVIC->IP[3] = 0x60 or NVIC->IP[3] = 6 << 28 to replace that lone code line above. The reason for that is because in CMSIS Core definitions, you can access each 8-bit segment on NVIC_PRI0_R register individually without considering other 24 bits. Bits 31~29 belong to the 4th segment, and it can be considered as an individual 8-bit segment without any relationship with other 24 bits in this register. The expression 6 << 28 means that a number 6 (0x6=0110B) is shifted left by 28 bits to make it become 0110B and locating it at bits 31~28. A similar idea is used for the NVIC_EN0_R register to enable PD3.

- In line 28, a user-defined C-function Enable_IRQ() is called to use an inline assembler to execute some Cortex-M4 assembly instructions to globally enable all interrupts and set priority level to 0 to enable all interrupts to be accepted. An option is that you can call an intrinsic function, __enable_irq(), which is defined by either Keil® ARM® MDK C/C++ Compiler or CMSIS Core, to perform this global-interrupt-enable function.

- An infinite while(1) loop is executed to wait for the PD3 interrupt to occur. During the waiting period, the pin PB0 in the GPIO Port B is reset to 0 to turn off the PB0 LED in the EduBASE Trainer in line 29.

- The code lines 31~34 contain the PD3 interrupt handler and the interrupt processing codes. The name of this handler, GPIOPortD_Handler, is defined in the system startup file,
