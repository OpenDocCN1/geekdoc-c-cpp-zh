![](bbox=[0.192, 0.098, 0.773, 0.386])

Figure 3.26. The Add New Item to Group wizard. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

+   8. Refer to Figure 3.25, you can find that the default group, Source Group 1, has been added into the Target 1 under the Project pane in the left. To add our project source file, MyProject.c, into this default source group, perform the following operations:
+   a. Right click on the Source Group 1 and select Add New Item to Group 'Source Group 1' to open the Add New Item to Group wizard, as shown in Figure 3.26.
+   b. Select C File (.c) as the template and enter MyProject into the Name box. Click the Add button to add this source file into our new project.
+   c. Add the following codes into this source file, as shown in Figure 3.27.
+   d. Go to File/Save menu item to save this source file. The function of this piece of codes is to setup and enable the GPIO port used for the User LED on the TMC41C123G EVB. Then send commands as digital outputs to turn on and off the LED with some time delay. A while() loop is used to make this project run in an infinite loop. You do not need to know all of these codes now and we will discuss these later in the following chapters. Your finished source file MyProject.c is shown in Figure 3.28.

+   9. Next we need to create our header file, MyProject.h, to define all GPIO and system SYSCTL registers used in our source file MyProject.c. Do the same steps as we did in step 1, right click on the Source Group 1, and select Add New Item to Group 'Source Group 1' to open the Add New Item to Group wizard. Then select Header File (.h) as the template and enter MyProject into the Name box, as shown in Figure 3.29. Click on the Add button to add this header file into our new project.

+   10. Enter the codes shown in Figure 3.30 into this header file. Your finished header file should match the one that is shown in Figure 3.31. Go to File/Save menu item to save this header file into our project. The codes in the header file are used to define all registers used in this project, include the GPIO and system control SYSCTL registers. The SYSCTL_RCGC2_R is a control register and the SYSCTL_RCGC2_GPIOF is a port F register used to connect and control the on-board user LED. The GPIO-related registers are data direction (DIR), digital output (DEN), and data (DATA) registers.