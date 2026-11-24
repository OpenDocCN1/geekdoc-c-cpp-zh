are easy to interface to and easy to control with a simple subset of commands. In the sections that follow we will cover the exact drivers used, but the point is that they were chosen more or less for ease of use and user base.

# COMPLETE DATA FLOW FROM USER TO DRIVER

Now that you have seen all the pieces of the puzzle from a hardware and software point of view, let's review exactly how these pieces all fit together. To begin with, the Propeller is running a number of drivers on multiple cores: NTSC graphics terminal, VGA graphics terminal, keyboard driver, and sound driver. Each of these drivers takes a single core. Now, by themselves, they don't do much. So the "glue" of the system is the CCP, which is pure Spin code that not only issues commands to the drivers, but also is the interface from the serial terminal running off-chip (the PC) and the Propeller chip itself.

Thus, the CCP runs on its own core, controlling the media cores, as well as handling user input from the serial line, which at its other end has a serial terminal running in VT100 mode, like PuTTY was used here. With the system in this known state, let's review exactly what happens in each phase when the system boots.

Initialization. After reset, the software simply loads each of the drivers for NTSC, VGA, keyboard, and serial. Finally, the main PUB start() method of the CCP is entered and the system begins listening to the serial line.

User input loop. As the user types over the serial terminal, the CCP listens to the input. Thus, there is a little toy editor that understands character input, backspace (editing), and the <RETURN> key, which means "process this line."

Processing and tokenization. When the user enters a line of text, the CCP has no idea what it means; thus, the text needs to be "processed" and tokenized into meaningful strings of data. The processing and tokenization phase results in an array of token strings—these might be text, numbers, or symbols—that are ready to be passed to the command processor for inspection.

Command processing and execution. The command processor is a handler that interrogates the previously tokenized input data and looks for commands in the stream. If a command is found, it continues to process the command pattern and looks for the parameters that should follow it. The parameters (if any) are extracted, and then the proper "handler" is entered. The handler is where the action happens. Each handler is connected to its respective driver and can send and receive messages from it. So when an NTSC command is parsed, for example, the handler simply calls the NTSC driver and passes the request for execution.

# Remote Procedure Call Primer

Even if you don't have a degree in computer science, you have probably used remote procedure calls, or RPCs, in one form or another, or even invented them unknowingly!