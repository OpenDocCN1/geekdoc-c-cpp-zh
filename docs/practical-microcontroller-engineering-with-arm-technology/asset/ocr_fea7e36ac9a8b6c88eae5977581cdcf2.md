+   - Add the TivaWare™ Peripheral Driver Library driverlib.lib lib file into the project. This library file is located at C:\ti\TivaWare_C_Series-2.0.1.11577\driverlib \rm4dk. By right clicking on the Source Group1 in the Project pane and selecting the Add Existing File ... item, one can add this library file into the project.

Now you can run the project by going to Debug\Run menu item. As the project runs, you can rotate the potentiometer VR2 with a small screw driver to change the analog input to the Vin– of the ACMP0 module. You can find that all four LEDs, PB3~PB0, become on and off when the input value is changed.

# ## 10.7 CHAPTER SUMMARY

This chapter provides general information about other ARM® Cortex®-M4 MCU related peripherals and their implementations; these peripherals include the Controller Area Network (CAN), Quadrature Encoder Interface (QEI), and Analog Comparators.

An introduction and overview about the CAN module and its architecture are given in Section 10.2. The overview and introduction include the CAN standard frame, extended frame, and CAN signal as well as error detections.

A functional block diagram about the CAN modules is provided in Section 10.2.4, and the CAN components and operational principle is discussed in Section 10.2.5. These discussions include:

+   - CAN Transmitting Message Objects
+   - CAN Receiving Message Objects
+   - CAN Module Interrupt Processing
+   - CAN Operate Modes
+   - CAN Initialization and Configuration Process
+   - CAN Clock and Baud Rate Configuration

A detailed discussion about all CAN module registers starts at Section 10.2.6. The CAN API functions provided by TivaWare™ Peripheral Driver Library is discussed in Section 10.2.8. A CAN module implementation example project is introduced in Section 10.2.9.

Starting at Section 10.3, the Quadrature Encoder Interface (QEI) is discussed and introduced. First an introduction and overview are given in Section 10.3.1.

The working principle of the increment rotary encoder and its application in a closed-loop control system is discussed in Sections 10.3.2 and 10.3.3. The discussion about the increment rotary encoder modules applied in the TMC4C123GH6PM MCU system is provided in Section 10.3.4. All control registers applied in these QEI modules are introduced in Section 10.3.5.

The QEI API functions provided by the TivaWare™ Peripheral Driver Library are discussed in detail in Section 10.3.8. A real implementation of using a rotary encoder for a closed-loop control system is discussed in Section 10.3.9. This implementation includes:

+   - Calibration of the rotary encoder with the QEI module.
+   - Building a closed-loop bang-bang control program by using the rotary encoder with the QEI module.