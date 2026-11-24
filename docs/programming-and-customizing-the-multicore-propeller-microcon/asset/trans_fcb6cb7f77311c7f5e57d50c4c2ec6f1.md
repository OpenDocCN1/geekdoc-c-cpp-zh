

the heat pump, the control board may be instructed to open the cooling tower bypass doors, allowing outside air to be sent into the rooms.

This "fresh air" mode of operation could also be used in conjunction with various gas sensors to react to an unhealthy air situation. For example, a buildup of carbon monoxide due to leaving a fire burning, a propane leak from a stove/heater, or even a broken sewer line allowing methane into the building all could be dangerous, even life-threatening situations. It would be possible, using sensors currently available from Parallax, to detect these situations and not only alert the building occupants by sounding an alarm, but also activate the "fresh air" mode.

This would bring fresh air indoors and vent the dangerous gases out of the building. In the event that a fire is detected, every room vent could be instructed to close in order to reduce the spread of smoke through the building and keep from feeding "fresh air" to the fire.

Another real-world requirement has to do with backpressure. When the blower fan turns on, it generates a specific number of cubic feet per minute of air. In order to operate properly, a certain amount of air must be allowed to exit the ducting system. If the room air registers are closed, backpressure may develop, possibly causing the condenser coil to freeze up, the blower fan to overheat, and the compressor to be damaged. With such serious consequences, avoiding backpressure in the system is a major concern.

Though a Peltier solid-state heat pump does not suffer from backpressure issues the way a typical HVAC compressor-based system would, we decided to implement the backpressure detection correction system in anticipation of dealing with real-world issues.

To make the concept both easy to implement and to understand, we decided to use the equivalent value of "100 percent open" of one air register as the minimum outlet amount that must be available whenever the blower fan and heat pump were running. This makes it simple, as it can be expressed as four of the room's registers set to 0 percent and one of the room's registers set to 100 percent, or as each of the five rooms' air registers set to a position of 20 percent open. A simple background routine was added to the master board software to manage distributing the "error" so backpressure would automatically be regulated by the system.

The Spin code to implement our backpressure detection is shown here:

```
' Check for Pressure Buildup
pressure := 0 ' Reset amount of Vent Openings
' We assume here that at least 1 vent must be at 100% or
' the total sum of all open vents should add to 100%
repeat count from 0 to 4 ' Calculate Total Vent Openings
    pressure := pressure + RoomCurrentVentPosPercent[count]
if pressure < 100 ' If this is true then there is not enough venting
    ' need to allocate the remainder
    totalvent := 0
    overpressure := 100 - pressure
    splitpressure := overpressure / 5
    pressure := overpressure
    repeat count from 0 to 4
        RoomCurrentVentPosPercent[count] := RoomCurrentVentPosPercent[count] + splitpressure
        totalvent := totalvent + RoomCurrentVentPosPercent[count]
else
    pressure := 0
```

## 摘要

The Propeller-powered HVAC green house, shown in Fig. 11-22, allowed us to explore parallel processing and distributed computing. We delved into sensor sampling, network communications, servo motor control, video display, and data recording.

The simplicity of the Spin language, combined with the power of objects, makes it straightforward to convert theories into test cases. It also allows us to avoid labor inertia—that reluctance we all have to abandon a design after discovering a fatal flaw or a simpler/better way to accomplish the task. The Propeller chip, with its multiple processors and large library of preexisting software objects, allows us to change direction easily and reduce the amount of time required to see results.

The “Exercises” section lists a small sample of the things we have considered exploring with our HVAC green house research platform. As real-world design criteria were taken into account when building the system, it may well be possible to implement the system in a new home or to retrofit an existing home. I would imagine it will only be a matter of time until someone implements a system such as this in an attempt to see if they can cut their heating and cooling costs, as well as make their home more comfortable.

![](img/f49ac5502ff0e4268887508723e34748_441_0.png)

Figure 11-22 The Propeller-powered HVAC green house hardware.

## 结语

At the time of this writing, we are continuing to develop software and test hardware for the model. We have recently obtained the liquid propane, methane, and carbon monoxide detectors, and plan to add the emergency venting routines to the model, as shown in Fig. 11-23.

**Notes** If you would like to download the complete source code sets for all the boards in the HVAC green house model, as well as view high-resolution color pictures of the unit’s construction and videos of the unit in action, please visit: ftp.propeller-chip.com/PCMProp/Chapter_11.

I would also like to take this opportunity to thank the team of amazing folks responsible for the creation of the HVAC green house model:

- Rick Abbot—Machining and mechanical fabrication
- Paul Atkinson—Schematic design, PCB fabrication and assembly

![](img/f49ac5502ff0e4268887508723e34748_442_0.png)

Figure 11-23 The room board LCD display when unsafe air conditions are detected.

- James Delaney—Software design, 3-D CAD design, and system assembly/testing
- Jake Ivey—Carpentry
- Gray Mack—Hardware prototyping, software design and implementation
- Parallax Inc.—Component supplier

I would also like to thank André LaMothe and Ken Gracey for inviting me to participate in this book and Chip Gracey for making the Basic Stamp and the Propeller chip a reality!

## 练习

During the creation of the house and the various discussions that ensued, some ideas were tossed around but not implemented that I thought might be a good “jumping off” point for anyone wanting to explore a system similar to this one. Some of the ideas would require little or no modification to the basic system as built.

- 1. Adding an IR (infrared) sensor to the master board. By adding an inexpensive IR receiver module and using the SIRC object to decode Sony IR signals, you could essentially use a handheld IR transmitter to control the system. In addition, the NTSC video output could be routed to a conveniently located TV monitor. This would allow the operator to review and change the system settings from their home entertainment system or to monitor the HVAC conditions using “picture in picture” technology available on many TV sets.

- 2. Adding an IR sensor to the room boards. The same IR sensor and SIRC object, when added to the room board, would allow the room occupant to control the temperature using a simple IR remote control (for example, use “channel up” and “channel down” signals to adjust the temperature set point).

- 3. Add speech synthesis to provide voice alerts. During an alarm condition (i.e., detected unhealthy air or fire), using verbal alerts would allow the room occupant to know to what the alarm issue relates without having to be close enough to the board to read the LCD screen. In addition, if an IR remote was being used to adjust the target temperature for the room, voice feedback could be used to “tell” the user what temperature they have selected

- 4. Select some rooms for “fresh” air and others for recirculated air. If some occupants preferred “fresh” air in their rooms, while others preferred recirculated air, it would be possible to meet both preferences by alternating the air-handling method between the rooms. To accomplish this, the air register in a selected room (or rooms) would be set to 100 percent open, while the air registers in the remaining rooms would be placed in the 100 percent closed position. Next, position the “bypass” doors to the “fresh air” positions, and start the blower fan. After a few moments, reverse the process for the rooms that have selected recirculated air.

