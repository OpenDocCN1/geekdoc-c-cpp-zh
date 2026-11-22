+   15. Use an intrinsic function __enable_irq() to globally enable all interrupts.
+   16. Use an infinite while(1) loop to wait for any possible interrupt to occur. During this waiting period, turn off the LED PB0 by using the GPIO Port B structure pointer (GPIOB->DATA).
+   17. Generate the interrupt handler void GPIO0_Handler(void) to handle interrupts coming from PD2.
+   18. Inside the handler, turn on the LED PB0 by using the GPIO Port B structure pointer (GPIOB->DATA). Then call the user-defined function SetSound() with an argument 25000 to send out a 400 Hz signal to the speaker.
+   19. Some necessary ending braces should be added to finish the while() loop and the main program.

# 5.2.5 Setup of the Include Path and Check the Debugger

Now you need to include the system header files by adding the include path and check the debugger used in the project. Perform the following operations to include this header file in your project:

+   - Go to Project|Options for Target 'Target 1' menu item.
+   - Then click on the C/C++ tab.
+   - Go to Include Paths box and browse to the folder where our header file tm4c123gh6pm.h is located, which is: C:\ti\TivaWare_C_Series-2.0.1.11577\inc. Select this folder and click on the OK button.

Perform the following operations to make sure that the debugger you are using is the Stellaris ICDI. You can do this checking as follows:

+   - Go to the Project|Options for Target 'Target 1' menu item to open the Options wizard.
+   - On the opened Options wizard, click on the Debug tab.
+   - Make sure that the debugger shown in the Use: box is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

# 5.2.6 Demonstrate Your Program

Perform the following operations to run your program and check the running results:

+   - Go to the Flash|Download menu item to download your program into the flash ROM.
+   - Go to the Debug|Start/Stop Debug Session to begin debugging your program. Click on the OK button on the 32-KB memory size limitation message box to continue.
+   - Then go to Debug|Run menu item to run your program.

As the project runs, the LED PB0 will be ON when you slide the DIP-SW2 to the ON position (or press the position switch SW3 since both are connected together), and a 400 Hz signal is sent to the speaker. The LED PB0 is OFF when you slide the DIP-SW2 back to the OFF position.

Based on these results, try to answer the following questions:

+   - Can you modify your codes to make any other LED, such as PB1~PB3, ON or OFF controlled by different interrupts coming from any other pins on the Port D, which are connected to the other DIP switches, such as DIP-SW2~DIP-SW4 in the EduBASE Trainer?
+   - What did you learn from this project?