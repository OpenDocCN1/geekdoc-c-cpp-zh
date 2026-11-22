+   • Select the correct debugger Stellaris ICDI in the Debug tab under the Project->Options for Target 'Target 1' menu item.

+   • Add the TivaWare™ Peripheral Driver Library driverlib.lib file into the project. This library file is located at C:\ti\TivaWare_C_Series-2.0.1.11577\driverlib\rvmdk. By right clicking on the Source Group 1 in the Project pane and selecting the Add Existing File ... item, one can add this library file into the project.

Now run the project to test the fuzzy logic controller for our DC motor closed-loop control system. You can find that the motor is periodically rotating and stopping. The step response of this fuzzy logic control system is shown in Figure 10.62, which is plotted based on the collected motor output velocity feedback values motor[] acquired from the QEIO module.

# 10.6 THE ANALOG COMPARATORS

Generally, an analog comparator provides the comparison function for two analog inputs (Vin+ and Vin–) to the comparator. The output of the analog comparator Vout is a digital or a logic signal with the following two possible values:

+   • Vout=1 if Vin+ > Vin–

+   • Vout=0 if Vin+ < Vin–

In the TM4C123GH6PM MCU system, two Analog Comparator modules, ACMP0 and ACMP1, are provided to enable users to perform the comparison:

+   • Between one external analog input and another external analog input.

+   • Between one external analog input with an internal programmable voltage reference.

+   • Between an external analog input and an individual or a shared external reference voltage.

Since two Analog Comparator modules are provided in the TM4C123GH6PM MCU system, two analog input pairs, Vin0– and Vin0+, Vin1– and Vin1+, can be mapped to C0– and C0+, and C1– and C1+, respectively. The corresponding outputs for these two modules are C0o and C1o.

# 10.6.1 The Analog Comparator Architecture and Functional Block Diagram

Figure 10.63 shows the architecture and functional block diagram of the Analog Comparator (AC) applied in the TM4C123GH6PM MCU system.

It can be found from Figure 10.63 that two Analog Comparator modules, ACMP0 and ACMP1, are identical and they are composed of three major parts: the AC Control/Status, the AC Voltage Reference and the AC Interrupt Control. Each part is composed of the corresponding registers. Let’s have a closer look at these registers to see what kind of control functions they can provide for these modules.

# 10.6.2 The Control Registers Used in the Analog Comparator Modules

Because of the similarity between two modules, let’s use the module 0 or ACOMP0 as an example to illustrate these registers.