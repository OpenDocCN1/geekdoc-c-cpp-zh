# # 1.3 Computer Software

In the previous section, we surveyed the components of a computer system, components referred to collectively as hardware. We also studied the fundamental operations that allow a computer to accomplish tasks: repeated fetching and execution of instructions. In this section, we focus on these all-important lists of instructions called computer programs or computer software. We will consider first the software that makes the hardware friendly to the user. We will then look at the various levels of computer languages in which software is written and at the process of creating and running a new program.

# ## Operating System

operating system (OS) software that controls interaction of user and computer hardware and that manages allocation of computer resources

booting a computer loading the operating system from disk into memory

The collection of computer programs that control the interaction of the user and the computer hardware is called the **operating system (OS)**. The operating system of a computer is often compared to the conductor of an orchestra, for it is the software that is responsible for directing all computer operations and managing all computer resources. Usually, part of the operating system is stored permanently in a read-only memory (ROM) chip so that it is available as soon as the computer is turned on. A computer can look at the values in read-only memory, but cannot write new values to the chip. The ROM-based portion of the OS contains the instructions necessary for loading into memory the rest of the operating system code, which typically resides on a disk. Loading the operating system into memory is called **booting the computer**.

Here is a list of some of the operating system's main responsibilities:

+   1. Communicating with the computer user: receiving commands and carrying them out or rejecting them with an error message.
+   2. Managing allocation of memory, processor time, and of other resources for various tasks.
+   3. Collecting input from the keyboard, touchpad, mouse, and other input devices, and providing this data to the currently running program.
+   4. Conveying program output to the screen, printer, or other output device.
+   5. Accessing data from secondary storage.
+   6. Writing data to secondary storage.

In addition to these responsibilities, the operating system of a computer with multiple users must verify each individual's right to use the computer and must ensure that each user can access only data for which he or she has proper authorization. When multiple programs are running on a computer concurrently, the OS makes sure that each one accesses only the memory and other resources specifically allocated to it.

An operating system that uses a command-line interface displays a brief message, called a *prompt*, that indicates its readiness to receive input, and the user then types a command at the keyboard. Figure 1.9 shows an entry of a UNIX command ( `ls temp/misc` ) requesting a list of the names of all the files ( `gridvar.o`,