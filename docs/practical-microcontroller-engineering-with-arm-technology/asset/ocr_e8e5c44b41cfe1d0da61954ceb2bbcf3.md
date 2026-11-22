C:\Keil_v5\ARM\Pack\Keil\TM4C_DFP\1.0.0\Device\Include\TM4C123.

Then click on the OK button to select this location.

5. Click on the OK button to close this wizard.

Refer to Section 4.5.7.3.34 in Chapter 4 to get more details for this operation.

Perform the following operation to select the correct debugger for this project:

+   1. Goto Project|Options for Target 'Target 1' menu item to open the Options wizard.
+   2. On the opened Options wizard, click on the Debug tab.
+   3. Make sure that the debugger shown in the Use: box is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

Now you can compile, download, and run the project to test the interrupt function.

As the project runs, press the position switch SW5, and you can find that all LEDs in the EduBASE Trainer and one three-color LED in the TM4C123GXL, EVB are on. But they are all off when pressing SW5 in the second time. Again and again pressing this switch, you can find that our project responded to each interrupt with no problem.

# 5.5 COMPARISON AMONG FOUR INTERRUPT PROGRAMMING METHODS

By developing and building our sample interrupt projects with four different methods as we did in the last sections, we can compare these methods to get some conclusions as listed below:

+   1. Comparably speaking, the Direct Register Access (DRA) methods look better in the coding process and interrupt configuration and handling process. Relatively speaking, the project NVICInt developed by using the CMSIS Core functions for the NVIC method is a little better than the project GPIOInt built by using the GPIO Interrupt-related registers method since the NVIC and GPIO structure pointers are used in the first method.
+   2. Another two projects, SDInt and CMSISInt, developed by using the Software Driver method, have a little longer codes with more coding process. In particular the project SDInt that is built by using the API functions provided by TivaWare™ Peripheral Driver Library involves a lot of function calls and make the project codes much longer compared with the coding process in the other three methods.
+   3. Summarily, the advantage of using the DRA method to develop interrupt projects is that the project coding process is easier with less code lines. However, the developers must have good understanding and knowledge about the details of the Cortex-M4 MCU and peripheral devices as well as all related registers and the NVIC interrupt mechanism.
+   4. The advantage of using the SD method to build interrupt projects is that most API functions in the TivaWare™ Peripheral Driver Library and in the CMSIS Core package provide a good path and an easy way to facilitate the coding and development process for the users, and the users do not need solid understanding about the microcontroller hardware and interrupt processing mechanism to build a professional interrupt application.

Developers can use any method to build their interrupt-related project, and this depends on the requirements of real applications and developing environments.