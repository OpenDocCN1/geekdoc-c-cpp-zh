+   7. Use the GPIOF structure pointer to access its PUR register to enable pull-up on the PF4 pin since we need to use SW1 to generate falling edges when it is pressed.
+   8. Use the GPIOB structure pointer to access its DEN register to set PB3~PB0 as digital pins.
+   9. Similarly, use GPIOB structure pointer to access its AFSEL register to enable the PB3 pin to work as the alternate function.
+   10. Use the GPIOB structure pointer to access its PCTL register to enable the PB3 pin to work as an alternate function to the Timer3B module. Now using the following steps to configure the Timer3B module to enable it to work as an Input Edge Count mode:
+   11. Use the TIMER3 structure pointer to access its CTL register to disable the Timer3B module.
+   12. Use the TIMER3 structure pointer to access its CFG register to configure it as a 16-bit timer mode.
+   13. Use the TIMER3 structure pointer to access its TBMR register to configure it as a capture mode.
+   14. Use the TIMER3 structure pointer to access its CTL register to configure the TBEVENT bit field as the falling-edge detector.
+   15. Use the TIMER3 structure pointer to load the start value (10) to its TBILR register.
+   16. Use the TIMER3 structure pointer to load the end value (5) to its TBMATCHR register.
+   17. Use the TIMER3 structure pointer to access its ICR register to clear any previous Timer3B capture mode match interrupt.
+   18. Use the TIMER3 structure pointer to access its IMR register to enable the Timer3B capture mode match interrupt.
+   19. Use the NVIC structure pointer to access its IP[] register to set up the Timer3B's interrupt priority level as 2 (010). Refer to Table 5.10 to get the IRQ number and Table 5.12 in Chapter 5 to get the bits range and numbers for the Timer3B module.
+   20. Use the NVIC structure pointer to access its ISER[] register to enable the Timer3B's interrupt. One point to be noted is that ISER[0] controls 32 interrupts whose IRQ is numbered from 0 to 31. For interrupts whose numbers are higher than 31, one needs to use ISER[1]. The bit number in the ISER[] register is equal to the IRQ number of each interrupt source.
+   21. Use the TIMER3 structure pointer to access its CTL register to enable the Timer3B module after these configurations and the timer begins to work.
+   22. Use the intrinsic function __enable_irq() to globally enable all interrupt sources.
+   23. Use a while() loop with the global flag intFlag to wait for all 5 edges to have been detected. Use the following steps for the codes inside the interrupt handler TIMER3B_Handler():
+   24. After an interrupt occurred, use the TIMER3 structure pointer to access its ICR register to clear this interrupt to enable it to occur in the future.
+   25. Use the GPIOF structure pointer to access its DATA register to turn on the blue LED that is connected to the PF2 pin to indicate that all 5 edges have been detected and that the counter has stopped its detecting work.
+   26. Reset the global flag intFlag to false to release the while() loop in the main program to stop the project.