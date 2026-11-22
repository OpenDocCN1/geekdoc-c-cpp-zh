3. Add the TivaWare™ peripheral driver library into the project since we need to use two API functions provided by that library.

Perform the following operations to include this header file path in your project:

+   • Go to the Project|Options for Target 'Target 1' menu item. Then click on the C/C++ tab.

+   • Go to the Include Paths box and browse to the folder where our header files are located, it is C:\ti\TivaWare_C_Series-2.0.1.11577. Select this folder and click on the OK button.

Perform the following operations to make sure that the debugger you are using is the Stellaris ICDI. You can do this checking as follows:

+   • Go to the Project|Options for Target 'Target 1' menu item to open the Options wizard.

+   • On the opened Options wizard, click on the Debug tab.

+   • Make sure that the debugger shown in the 'Use: box is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

Perform the below operations to add the TivaWare™ peripheral driver library into the project:

+   • Go to the Project pane and right click on the Source Group 1 item, and select the Add Existing Files to Group 'Source Group 1' menu item.

+   • Browse to the folder where the library file is located, which is C:\ti\TivaWare_C_Series-2.0.1.11577\driverlib\rvmdk. Then select the library file driverlib.lib and click on the Add button. Click on the Close button to finish this step.

# 7.2.6 Build and Demonstrate Your Program

As the project runs, the LED PB3~PB0 will be ON or OFF based on the intensity of the light hitting at the photosensor, and you can change those LEDs by exposing or covering the photosensor by hands. Also, you can change the color of the 3-color LED by rotating the potentiometer with a small screw driver. As this is changing, the color of the LED is modified from red, blue, green and white. You can hear a low-frequency audio signal sound coming from the speaker, and this is the output of the temperature sensor LM45. Based on these results, try to answer the following questions:

+   • Why the color on the three-color LED changed and why four LEDs, PB3~PB0 changed? Can you change the frequency of the audio signal sound coming from the speaker? How?

+   • What did you learn from this project?

# 7.3 Lab7_3

# 7.3.1 Goal

This project allows students to become familiar with PWM modules by building a PWM project to drive a 12V DC motor in a changing-duty-cycle mode with the DRA method. Two switch buttons, SW2 and SW3 installed in the EduBASE ARM™ Trainer, are used as two trigger sources to change the duty cycle of the PWM output via M1PWM5 pin or PWM Module 1 Generator 2.

# 7.3.2 Data Assignment and Hardware Configuration

Refer to Section 7.6.8 and Figure 7.48 to configure and connect the hardware, including an external 12V DC power supply connected to terminal T3, a 12V DC motor with fan connected to terminals M1 and M2, and a jumper