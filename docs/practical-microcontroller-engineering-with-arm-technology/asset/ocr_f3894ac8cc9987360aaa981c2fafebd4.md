# Practical Laboratory

# Laboratory 7: ARM® Cortex®-M4 GPIO Parallel Port Programming

# 7.0 Goals

This laboratory exercise allows students to learn and practice ARM® Cortex®-M4 GPIO parallel ports programming by developing four labs.

+   1. Program Lab7_1 lets you build a 4 x 4 keypad interfacing project to use the DRA method to perform key-code scanning and key-code reading process to identify the key pressed by the user as the project runs.
+   2. Program Lab7_2 enables students to build an ADC project to use the ADC sample sequencer 1 (SS1) interrupt to collect analog input signals from channels 1, 2, and 8, and to display the conversion results on three different peripherals on the EduBASE ARM® Trainer.
+   3. Program Lab7_3 allows students to familiar with PWM modules by building a PWM project to drive a 12V DC motor in a changing-duty-cycle mode with the DRA method.
+   4. Program Lab7_4 enables students to build a PWM project using the Software Driver method to drive a DC motor with a modified-duty-cycle mode. In this project, some API functions provided by the TivaWare™ Peripheral Driver Library are utilized to simplify the coding process. The duty cycle is changed by pressing two switch buttons, SW2 and SW3, in the EduBASE ARM® Trainer.

After completion of these programs, you should understand the basic architecture and operational procedure for most popular GPIO-related peripheral devices, including the ADC and PWM modules installed in the TM4C123GH6PM MCU system. You should be able to code some sophisticated programs to access the desired peripheral devices to perform desired control operations via GPIO parallel ports.

# 7.1 Lab7_1

# 7.1.1 Goal

In this project, students need to build a 4 x 4 keypad interfacing project to use the DRA method to perform key-code scanning and key-code reading process to identify the key pressed by the user as the project runs. The interrupt mechanism is used to generate an interrupt via GPIO Port A when a key is pressed and handled by the interrupt handler GPIOA_Handler().

# 7.1.2 Data Assignment and Hardware Configuration

No hardware configuration is needed in this project. Refer to Figure 7.3 to get a detailed hardware configuration about this keypad architecture and connection in the Trainer.

# 7.1.3 Development of the Source Code

Only a C code file is used in this project since it is a simple application without needing any header file.

+   1. Create a new folder named Lab7_1 under the folder C:\ARM Lab Projects\Chapter 7 in the Windows Explorer.
+   2. Create a new uVision5 project named Lab7_1 and save this project to the folder Lab7_1 that is created in step 1 above.
+   3. On the new wizard, you need to select the device (MCU) for this project. Expand three icons, Texas Instruments, Tiva C Series, and TM4C123x Series, and select the target device TM4C123GH6PM from the list by clicking it. Click on the OK to close this wizard.