![](bbox=[0.085, 0.095, 0.915, 0.65])

# Figure 10-8 System-level modular schematic.

For this project, it was decided to use NTSC, VGA, audio, serial, and PS/2 keyboard devices. This uses up a minimum of five processing cores, leaving us three cores for other things and for future expansion. Of course, one core is used for the CCP; thus, we are left with two ultimately for expansion. As shown in the figure, the NTSC signal is on pins 12, 13, and 14; VGA is on pins 16...23; audio is on pin 10 (or 11); the PS/2 keyboard is connected to pins 26 and 27; and finally, the serial is on pins 30 and 31. This is basically a standard Propeller Board Rev. C/D pin map. Table 10-1 shows the pin map in more detail.

However, if you want to design your own system and move things around, this is no problem; you simply have to make slight changes in each of the drivers to accommodate