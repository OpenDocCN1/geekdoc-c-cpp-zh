
that instruction. Next, the CPU performs the actual manipulation, or processing, of the data it retrieved. The CPU stores the results in main memory.

The CPU can perform such arithmetic operations as addition, subtraction, multiplication, and division. The CPU can also compare the contents of two memory cells (for example, which contains the larger value? Are the values equal?) and make decisions based on results of that comparison.

The circuitry of a modern CPU is housed in a single integrated circuit or chip, millions of miniature circuits manufactured in a sliver of silicon. A processor's current instruction and data values are stored temporarily inside the CPU in special high-speed memory locations called registers.

Some multiprocessor computers have multiple CPU chips or a multi-core processor (a single chip containing multiple CPUs). These computers are capable of faster speeds because they can process different sets of instructions at the same time.

## Input/Output Devices

We use input/output (I/O) devices to communicate with the computer. Specifically, they allow us to enter data for a computation and to observe the results of that computation.

You will be using a keyboard as an input device and a monitor (display screen) as an output device. When you press a letter or digit key on a keyboard, that character is sent to main memory and is also displayed on the screen at the position of the cursor, a moving place marker (often a blinking line or rectangle). A computer keyboard has keys for letters, numbers, and punctuation marks plus some extra keys for performing special functions. The twelve function keys along the top row of the keyboard are labeled F1 through F12. The activity performed when you press a function key depends on the program currently being executed; that is, pressing F1 in one program will usually not produce the same results as pressing F1 in another program. Other special keys enable you to delete characters, move the cursor, and “enter” a line of data you typed at the keyboard.

Other common input devices provide pointing capability to allow you to select an operation. Moving a mouse around on your desktop or dragging your finger across a touchpad moves the cursor (normally an arrow, vertical line, or a small rectangle) displayed on the screen. You select an operation by moving the cursor to a word or icon (picture) that represents the computer operation you wish to perform and then clicking a button to activate the operation selected.

A screen provides a temporary display of information. If you want hard copy (a printed version) of some information, you must send that information to an output device called a printer.

## Computer Networks

The explosion we are experiencing in worldwide information access is primarily due to the fact that computers are now linked together in networks so they can communicate with one another. In a local area network (LAN), computers and other

## FIGURE 1.7 Local Area Network

![](img/e2e5ec857f54673e4aa2136a3f11f564_43_0.png)

- **file server**: the computer in a network that controls access to a secondary storage device such as a hard disk
- **wide area network (WAN)**: a network such as the Internet that connects computers and LANs over a large geographic area
- **World Wide Web (WWW)**: a part of the Internet whose graphical user interfaces make it easy to navigate network resources
- **graphical user interface (GUI)**: pictures and menus used to allow user to select commands and data
- **modem**: device that converts binary data into analog signals that can be transmitted between computers over telephone lines

devices in a building are connected by cables or a wireless network, allowing them to share information and resources such as printers, scanners, and secondary storage devices (Fig. 1.7). A computer that controls access to a secondary storage device such as a large hard disk is called a file server.

Local area networks can be connected to other LANs using the same technology as telephone networks. Communications over intermediate distances use phone lines, fiber-optics cables or wireless technology, and long-range communications use either phone lines or microwave signals that may be relayed by satellite (Fig. 1.8).

A network that links many individual computers and local area networks over a large geographic area is called a wide area network (WAN). The most well-known WAN is the Internet, a network of university, corporate, government, and public-access networks. The Internet is a descendant of the computer network designed by the U.S. Defense Department's 1969 ARPANet project. The goal of the project was to create a computer network that could continue to operate even if partially destroyed. The most widely used aspect of the Internet is the World Wide Web (WWW), the universe of Internet-accessible resources that are navigable through the use of a graphical user interface (GUI).

If you have a computer with a modem, you can connect to the information superhighway through a telephone line, television or fiber-optic cable, or through wireless or satellite communications. A modem (modulator/demodulator) converts binary computer data into audio tones that can be transmitted to another computer over a normal telephone circuit. At the computer on the receiving end, another modem converts the audio tones back to binary data.

Early modems for telephone lines transmitted at only 300 baud (300 bits per second). Today's modems can transmit over 150 megabits per second, if attached to a line that handles such speeds.

## FIGURE 1.8 A Wide Area Network with Satellite Relays of Microwave Signals

![](img/e2e5ec857f54673e4aa2136a3f11f564_44_0.png)

- cable Internet access two-way high-speed transmission of Internet data through your local cable TV channels available over the coaxial cable that carries cable television signals

Cable Internet access brings Internet data to your computer at speeds of several billion bits per second using the same coaxial cable that carries cable TV. Wireless and satellite communications provide data speeds comparable to cable.

## EXERCISES FOR SECTION 1.2

### Self-Check

- 1. If a computer executes instructions to sum the contents of memory cells 2 and 999 in Fig. 1.4 and store the result in cell 0, what would then be the contents of cells 0, 2, and 999?
- 2. One bit can have two values, 0 or 1. A combination of 2 bits can have four values: 00, 01, 10, and 11. List all of the values you can form with a combination of 3 bits. Do the same for 4 bits.
- 3. List the following in order of smallest to largest: byte, bit, WAN, main memory, memory cell, LAN, secondary storage.

## 1.3 Computer Software

In the previous section, we surveyed the components of a computer system, components referred to collectively as hardware. We also studied the fundamental operations that allow a computer to accomplish tasks: repeated fetching and execution of instructions. In this section, we focus on these all-important lists of instructions called computer programs or computer software. We will consider first the software that makes the hardware friendly to the user. We will then look at the various levels of computer languages in which software is written and at the process of creating and running a new program.

### Operating System

- operating system (OS) software that controls interaction of user and computer hardware and that manages allocation of computer resources

The collection of computer programs that control the interaction of the user and the computer hardware is called the **operating system (OS)**. The operating system of a computer is often compared to the conductor of an orchestra, for it is the software that is responsible for directing all computer operations and managing all computer resources. Usually, part of the operating system is stored permanently in a read-only memory (ROM) chip so that it is available as soon as the computer is turned on. A computer can look at the values in read-only memory, but cannot write new values to the chip. The ROM-based portion of the OS contains the instructions necessary for loading into memory the rest of the operating system code, which typically resides on a disk. Loading the operating system into memory is called **booting the computer**.

- booting a computer loading the operating system from disk into memory

- 1. Communicating with the computer user: receiving commands and carrying them out or rejecting them with an error message.
- 2. Managing allocation of memory, of processor time, and of other resources for various tasks.
- 3. Collecting input from the keyboard, touchpad, mouse, and other input devices, and providing this data to the currently running program.
- 4. Conveying program output to the screen, printer, or other output device.
- 5. Accessing data from secondary storage.
- 6. Writing data to secondary storage.

In addition to these responsibilities, the operating system of a computer with multiple users must verify each individual's right to use the computer and must ensure that each user can access only data for which he or she has proper authorization. When multiple programs are running on a computer concurrently, the OS makes sure that each one accesses only the memory and other resources specifically allocated to it.

An operating system that uses a command-line interface displays a brief message, called a _prompt_, that indicates its readiness to receive input, and the user then types a command at the keyboard. Figure 1.9 shows an entry of a UNIX command ( `ls temp/misc` ) requesting a list of the names of all the files ( `gridvar.o`,
