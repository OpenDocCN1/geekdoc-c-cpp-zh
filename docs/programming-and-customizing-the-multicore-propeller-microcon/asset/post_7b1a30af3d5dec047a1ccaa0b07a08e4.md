
same time can still result in corrupted data. This typically happens when one cog is partially done updating a group of values that another cog is reading. The cog doing the reading might read two new values and one old value, for example. The Propeller has built-in memory semaphore bits, called locks, that can be incorporated into code to prevent these memory collisions. Other common memory bugs include forgetting to use the @ operator to pass an address of a variable to a method instead of its value. For Spin methods that get launched into new cogs, make sure to allocate enough stack space for them, because another common bug happens when a method running in another cog doesn't have enough stack for all the calculations it needs to do.

Liberal use of debugging tools with each step of application development will help keep bugs out and reduce overall development time. The TV_Terminal object can be used to display messages from the Propeller chip as well as to test certain demonstration objects posted to the Parallax Object Exchange. The Parallax Serial Terminal software and its accompanying object are also excellent for simple tests, and the PST Debug Lite object can further automate some of the debugging tasks. ViewPort provides an IDE-style debugger along with graphical analysis tools for debugging, testing, and verification. For assembly language debugging, the PASD is a must. All of these software packages make use of objects that reside in one of the Propeller microcontroller's cogs and communicate with PC software to provide variable information and status.

Remember that if you run into a bug that's a real brain teaser, check back with the list at the start of the “Common Multiprocessor Coding Mistakes” section. Also, keep in mind that different segments of code in a multicore application are executed simultaneously. This will help prevent bugs as well as make the ones that do appear in your code easier to spot.

## Exercises

- 1. Incorporate the ASM timestamp code into a building block object.
- 2. Design a full timekeeping object.
- 3. Expand the Keyboard_Demo object so that it allows you to enter numeric values that can be placed into variables. Hint: Save time by borrowing and modifying DecIn code from the Parallax Serial Terminal object.

This page intentionally left blank

## SENSOR BASICS AND MULTICORE SENSOR EXAMPLES

Andy Lindsay

### Introducing Sensors by Their Microcontroller Interfaces

The Propeller microcontroller's multicore architecture greatly simplifies getting information from many sensors and sensor arrays. The techniques for monitoring run-of-the-mill sensors like switches and resistive elements with the Propeller are similar to those used with most microcontrollers. However, thornier problems such as collecting measurements in parallel can be overcome with programs that make different cores (cogs) monitor different sensors or arrays of sensors. Other cogs can also be programmed to process and store the sensor measurements, and, in most designs, there will still be cogs left over for communication, display, and other application-specific tasks.

This chapter breaks sensors down into their most common microcontroller interfaces and then demonstrates how to measure an example sensor from each interface. With this approach, the chapter introduces a wide variety of sensors with just a few examples. For instance, a photoresistor is a sensor whose resistance varies with light. This light sensor can be replaced easily with sensors whose resistances vary with other quantities, such as rotation, salinity, temperature, or surface reflectivity. These four examples are still just the first few entries in a long list of resistive sensors. It turns out that the list gets even longer because the same circuit that is used to measure resistive sensors can also be used to measure capacitive sensors, and the technique used to measure those sensors also applies to certain diode, transistor, and conductivity sensors. So, the simple light sensor really represents an entire class of resistive, capacitive, and other sensors that can be used to measure a wide variety of physical quantities. With that in mind, here is a list of the common microcontroller/sensor interfaces introduced in this chapter:

- On/off
- Resistive, capacitive, diode, transistor, and other
- Pulse and duty cycle outputs
- Frequency outputs
- Voltage outputs
- Synchronous serial
- Asynchronous serial

To further simplify sensor measurements, the Propeller Object Exchange web site (obex.parallax.com) shown in Fig. 4-1 has prewritten objects for many sensors that can serve as “building blocks” for an application. These building block objects can take care of many difficult programming tasks. They can also boil down sensor monitoring to a simple method call that returns the measurement, or, in some cases, a Start method call that arranges for an object to keep one or more variables in an application updated with the latest measurement(s).

![](img/f49ac5502ff0e4268887508723e34748_138_0.png)

Sensor-intensive applications tend to examine measurements and react to them on-the-fly or store them for later analysis, or sometimes both. Figure 4-2 shows examples of audio-spectrum analysis and a prototyping adapter for SD card data storage. These are two examples that address processing and storage included in this chapter. The treatment of processing and storage is not covered in depth here because examples will be plentiful in the project-oriented chapters that follow.

![](img/f49ac5502ff0e4268887508723e34748_139_0.png)

![](img/f49ac5502ff0e4268887508723e34748_139_1.png)

Figure 4-2 Audio signal frequency analysis and SD card adapter.

The examples in this chapter provide some basics on how a variety of sensors work, how the Propeller microcontroller interacts with different sensors to get measurements, and how to write programs that orchestrate the microcontroller's interactions with the sensors. Wherever possible, pointers to more information are included. In general, www.parallax.com has a page for any given sensor that Parallax manufactures or distributes, and the first place to look for more information about a given sensor would be in the Downloads section on the sensor's product page.

**Resources:** Demo code and other resources for this chapter are available for free download from ftp.parallax-chip.com/PCMProp/Chapter_04.

### On/Off Sensors

On/off sensors send high or low signals, depending on whether a certain physical property was detected. The most common on/off sensors are pushbuttons and switches; other examples include infrared and beam-break detectors. Many more sophisticated sensor modules include an onboard microcontroller and/or onboard electronics to provide an on/off output for reduced prototyping effort at a higher price. Examples of this kind of sensor include the Parallax passive infrared (PIR) sensor for motion detection, sound level sensors, and gas sensors such as carbon monoxide, methane, and Propane gas. Figure 4-3 shows examples of some of these sensors, including the pushbutton switches, PIR, and carbon monoxide sensors.

**Tip:** With some extra work, or in some cases with an object from the Propeller Object Exchange, the raw sensor mounted on the PCB-based modules can be monitored directly by the Propeller chip.

### PUSHBUTTONS

Figure 4-4 shows two example pushbutton contact sensor circuits, one with a pull-up resistor, and the other with a pull-down resistor. When a Propeller I/O pin is set to input, pressing the button in the circuit on the left causes a cog's ina register to store a binary-1 in the bit that holds that I/O pin's input state. For example, if a pushbutton circuit is connected to P21, ina[21] would return a 1 if the button is pressed or a 0 if it is released. The circuit on the right will result in the opposite values: 1 if released, 0 if pressed.

**Caution:** Always include that pull-up or pull-down resistor; do not leave it out. If the pull-up or pull-down resistor is left out, the I/O pin becomes an antenna when the button is not pressed. So the binary-1/0 result would depend on nearby electric fields or, in some cases, nearby I/O pin states, which can fluctuate. In other words, without the pull-up or pull-down resistors, there's no telling what the I/O pin will detect when the button is not pressed. This is why pull-up and pull-down resistors are incorporated into circuits involving electrical contact.
