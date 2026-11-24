be a simple thing to remember, but especially at first, it’s all too easy to forget. Once forgotten, obvious bugs can start to seem subtle and difficult to find, at least until the results of some test provides the necessary reminder. So, start your parallel processing-think memory exercises as you go through this chapter by keeping in mind that segments of multicore Propeller application code get executed in parallel by more than one cog.

**Resources:** Demo code and other resources for this chapter are available for free download from ftp.propeller-chip.com/PCMProp/Chapter_03.

# Propeller Features That Simplify Debugging

The Propeller microcontroller’s architecture, programming language, and design conventions that object authors adhere to don’t just simplify application development—they help prevent a myriad of coding errors that could otherwise plague application developers.

# ARCHITECTURE THAT PREVENTS BUGS

While designing the Propeller microcontroller, one of Chip Gracey’s first and foremost goals was to distill its design so that the rules for accomplishing any task would be simple and straightforward. Two examples where this design approach prevents a variety of bugs are in I/O pin and memory access.

There are some multicore microcontroller designs where each processor has direct access to only its own bank of I/O pins, so extra communication steps are necessary for a core to interact with an I/O pin outside of its bank. In contrast, with the Propeller chip, any cog or group of cogs can influence any Propeller microcontroller I/O pin or group of I/O pins at any time. Each cog has its own output and direction registers for all I/O pins, and to make I/O pin states follow a simple set of rules, all the cogs’ I/O pin direction and output settings pass through the top set of OR gates shown in Fig. 3-1. With this arrangement, if one cog sets an I/O pin register bit to output, a different cog can still leave its I/O pin direction register bit set to input, and even monitor the state of the I/O pin to find out what signals the other cog is transmitting.

The rule for multiple cogs controlling outputs is also simple. If one or more cogs control the same I/O pin output, a cog sending a high (binary 1 in the output register bit) will win and the I/O pin will be set high, even if other cogs have binary 0s in the same output register bits. This scheme makes it possible for one cog to modulate higher-speed on/off carrier signals that another cog is transmitting. Whenever the modulating cog sends a high signal, the carrier signal’s low signals don’t make it through. When the modulating cog sends a low signal, the carrier’s high and low signals can make it through. Figure 3-2 shows an example where the upper trace is the signal from two cogs