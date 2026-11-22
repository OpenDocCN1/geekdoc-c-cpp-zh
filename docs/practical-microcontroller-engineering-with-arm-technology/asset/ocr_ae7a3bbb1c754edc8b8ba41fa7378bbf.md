Four column elements are used in this vector table starting from interrupt 0 (exception 16):

+   - The first column is the Cortex-M4 pseudo assembly instruction, DCD, which is used to define a 32-bit or a word constant. This constant is a 32-bit entry address of the ISR for the corresponding interrupt.
+   - The second column is the 32-bit constants or entry addresses of the ISR for matched interrupts. These constants or vectors are default handlers for interrupts defined for the TM4C123GH6PM MCU system. Generally one can use these default handlers as the names of ISRs in the user’s program to access related ISRs to respond to the related interrupts. Of course, one can change these handlers’ names to meet the needs of the real applications. However, the names of the handlers in this startup file must be identical to those names of the ISRs used in the user’s program.
+   - The third column lists all IRQ numbers for interrupts. The IRQ numbers start from 0. These IRQ numbers are very important since one needs to use them to find the bit locations for the related interrupts in the NVIC Priority Register NVIC_PRI_R and in the NVIC Set Enable Register NVIC_EN_R as discussed in the last section.
+   - The fourth column lists all peripherals related to the vectors.

Now let's provide an example to illustrate how to configure and set up an interrupt and its handler based on Tables 5.10–5.13 and Figure 5.7.

For example, we want to set up and configure an interrupt for GPIO Port D. Perform the following operations to complete this job:

+   1. Find the IRQ number for this interrupt from Table 5.10. The IRQ number for the GPIO Port D is 3.
+   2. Based on Table 5.11, obtain the group number of the priority register (n). The IRQ number is 3. In order to make the equation 3 = interrupt [4n + 3] hold, n must be 0. This means that we need to use group 0 priority register NVIC_PRI0_R with bits 31–29 to configure the priority level for the GPIO Port D. Since the IRQ number of this port is 3, we can set the priority level for this port as 3, or 0x3 (011B), in bits 31–29 on the NVIC_PRI0_R. This setup can be written as NVIC_PRI0_R = 0x600000000 in the user’s program.
+   3. Based on Table 5.13, obtain the bit field in the NVIC Set Enable Register to enable this port. Since the IRQ number of the Port D is 3, the bit 3 in the NVIC_EN0_R register should be set to 1 to enable this port. This setup can be written as NVIC_EN0_R = 0x8 in the user program (0x8 = 00001000B).
+   4. Based on Figure 5.7, locate the name of the ISR or the handler for the GPIO Port D interrupt. It can be found from Figure 5.7 that the handler for this interrupt is GPIOPortD_Handler. You can directly copy this handler into your program as the ISR to respond the interrupt triggered by the GPIO Port D.

Now we are ready to develop our interrupt projects to handle various interrupt requests coming from the different sources. Let's have a global picture about the interrupts and related components used in various interrupts again to refresh our brain.

# 5.3.5 The GPIO Interrupt Handling and Processing Procedure

When all related Interrupt Control Registers for a GPIO Port and pins have been initialized and configured, the system is ready to accept and respond to any interrupt.