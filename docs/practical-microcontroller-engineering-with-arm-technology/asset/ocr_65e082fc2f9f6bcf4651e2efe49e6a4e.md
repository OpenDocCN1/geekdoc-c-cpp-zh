20. Also another GPIO function GPIOPinWrite(GPIO_PORTG_BASE, GPIO_PIN_4, 0x0); is called to reset PC4 to 0 to send a LOW during the first half-cycle of 400 Hz signal to the speaker in the EduBASE Trainer.

21. A system control API function SysCtlDelay(50000); is called to delay the program about 1.25 ms to keep the LED PBO OFF for a while and provides another half-cycle time (1.25 ms) for a 400-Hz signal sent to the speaker.

22. Some necessary ending braces should be added to finish the while() loop, the if() statement, and the main program.

# 4.3.5 Setup of the Include Path and Linking of the Static Library

Now you need to include the system header files by adding the include path and link the static TiveWare Peripheral Driver Library by adding that library into the project.

Refer to Section 4.5.7.3.3.4 to add this include path into the project. Perform the following operations to link this library with our project:

+   - In the Project pane, expand the Target folder and right click on the Source Group 1 folder and select Add Existing Files to Group > Source Group 1.
+   - Browse to find the library, the TivaWare™ Peripheral Driver Library, which is located at C: \ti\TivaWare_C_Series-2.0.1.11577\driverlib\rvmdk in your host computer and the library is driverlib.lib.
+   - Select this library by clicking on it and click on the Add button to add it into your project.

Now you can compile your program by going to Project>Build target menu item. However, before you can download your program into the flash memory in the EVB, make sure that the debugger you are using is the Stellaris ICDI. You can do this checking as follows:

+   - Go to the Project > Options for Target 'Target 1' menu item to open the Options wizard.
+   - On the opened Options wizard, click on the Debug tab.
+   - Make sure that the debugger shown in the Use: box is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

# 4.3.6 Demonstrate Your Program

Perform the following operations to run your program and check the running results:

+   - Go to the Flash>Download menu item to download your program into the flash ROM.
+   - Go to the Debug>Start/Stop Debug Session to begin debugging your program. Click on the OK button on the 32KB memory size limitation message box to continue.
+   - Then go to Debug>Run menu item to run your program.

As the project runs, the LED PB0 will be ON when you slide the DIP-SW1 to the ON position or press the SW2 position switch. Also a 400-Hz signal is sent to the speaker during the SW2 switch is pressed or DIP-SW1 is kept in the ON position. The LED PB0 will stop flashing when you slide the DIP-SW1 back to OFF position, and no signal is sent to the speaker.

Based on these results, try to answer the following questions:

+   - Can you modify your codes to control any other LED, such as PB1~PB3, by checking the other DIP switches, such as DIP-SW2~DIP-SW4 in the EduBASE Trainer?
+   - Can you modify your codes to send to the speaker with other frequency?
+   - What did you learn from this project?