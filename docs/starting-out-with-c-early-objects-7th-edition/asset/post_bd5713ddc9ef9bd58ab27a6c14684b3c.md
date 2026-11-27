
## CHAPTER 1 Introduction to Computers and Programming

## TOPICS

- 1.1 Why Program?
- 1.2 Computer Systems: Hardware and Software
- 1.3 Programs and Programming Languages
- 1.4 What Is a Program Made of?
- 1.5 Input, Processing, and Output
- 1.6 The Programming Process
- 1.7 Tying It All Together: Hi! It's Me

## 1.1 Why Program?

CONCEPT: Computers can do many different jobs because they are programmable.

Every profession has tools that can make its job easier to do. Carpenters use hammers, saws, and measuring tapes. Mechanics use wrenches, screwdrivers, and ratchets. Electronics technicians use probes, scopes, and meters. For each profession, there can be tools that belong to a single profession. For example, surgeons have certain tools that are designed specifically for surgical operations. Those tools probably aren’t used by anyone other than surgeons. There are some tools, however, that are used in several professions. Screwdrivers, for instance, are used by mechanics, carpenters, and many others.

The computer is a tool that is used by so many professions, it cannot be easily categorized. It can perform so many different jobs that it is perhaps the most versatile tool ever made. For the accountant, computers balance books, analyze profits and losses, and prepare tax reports. For factory workers, robots monitor and control the manufacturing process. For engineers, computers analyze the mechanics of various systems in an automobile and pinpoint hard-to-find problems.

What makes the computer so useful? Quite simply, the computer can do such a wide variety of tasks because it can be programmed. It is a machine specifically designed to follow instructions.

Because of the computer's programmability, it doesn't belong to any single profession. Computers are designed to do whatever job their programs, or software, tell them to do.

Computer programmers do a very important job. They create software that transforms computers into the specialized tools of many trades. Without programmers, the users of computers would have no software to run on them. Computers would not be able to do anything.

Computer programming is both an art and a science. It is an art because every aspect of a program should be designed with care and judgment. Listed below are a few of the things that must be designed for any real-world computer program:

- The logical flow of the instructions
- The mathematical procedures
- The appearance of the screens
- The way information is presented to the user
- The program's "user-friendliness"
- Manuals and other forms of written documentation

There is also a scientific, or engineering side to programming. Because programmers are trying to solve problems, they often write a list of the first things they must do, and then a list of what is required. This demands patience and persistence of the programmer. Writing software demands discipline as well. Programmers must learn special languages like C++ because computers do not understand English or other human languages. C++ and other programming languages have strict rules that must be carefully followed.

Both the artistic and scientific nature of programming makes writing computer software like designing a car. Both cars and programs should be functional, efficient, powerful, easy to use, and pleasing to look at.

## 1.2 Computer Systems: Hardware and Software

### Software

CONCEPT: All computer systems consist of similar hardware devices and software components. This section provides an overview of standard computer hardware and software organization.

### Hardware

Hardware refers to the physical components that a computer is made of. A computer, as we generally think of it, is not an individual device, but a system of devices. Like the instruments in a symphony orchestra, each device plays its own part. A typical computer system consists of the following major components:

- The central processing unit (CPU)
- Main memory (random-access memory, or RAM)
- Secondary storage devices
- Input devices
- Output devices

The organization of a computer system is depicted in Figure 1-1.

### Figure 1-1

![](img/c9f24889fd2f47832bbfd58a740f2229_54_0.png)

### The CPU

At the heart of a computer is its central processing unit, or CPU. The CPU's job is to fetch instructions, follow the instructions, and produce results. The CPU consists of two parts: the control unit and the arithmetic and logic unit (ALU). The control unit coordinates all of the computer's operations. It is responsible for determining where to get the next instruction and regulating the other major components of the computer with control signals.

The arithmetic and logic unit, as its name suggests, is designed to perform mathematical operations. The organization of the CPU is shown in Figure 1-2.

### Figure 1-2

![](img/c9f24889fd2f47832bbfd58a740f2229_55_0.png)

A program is a sequence of instructions stored in the computer's memory. When a computer is running a program, the CPU is engaged in a process known as the fetch-decode-execute cycle. The steps in the fetch-decode-execute cycle are as follows.

- **Fetch**: The CPU's control unit fetches, from main memory, the next instruction in the sequence of program instructions.
- **Decode**: The instruction is encoded in the form of a number. The control unit decodes the instruction and generates an electronic signal.
- **Execute**: The signal is routed to the appropriate component of the computer (such as the ALU, a disk drive, or some other device). The signal causes the component to perform an operation.

These steps are repeated as long as there are instructions to perform.

### Main Memory

Commonly known as random-access memory, or RAM, the computer's main memory is a device that holds information. Specifically, RAM holds the sequences of instructions in the programs that are running and the data those programs are using.

Memory is divided into sections, or cells, that each hold an equal amount of data. Each cell typically contains eight "switches" that may be either on or off. A switch that is in the on position represents a 1, while one in the off position represents a 0. The computer stores data by setting the switches in a memory cell to a pattern that represents a piece of information. Each of these binary digits, or bits, which stands for binary digit. Each cell, which is a collection of eight bits, is known as a byte.

Bytes are grouped together to make words. On most computers a word contains four bytes. Each word is assigned a unique number known as an address. The addresses are ordered from lowest to highest. A word is identified by its address in much the same way a post office box is identified by an address. Figure 1-3 shows a group of memory cells, each of which contains one byte of information. Sample data is stored in memory. The number 149 is stored in the word with address 16, and the number 72 is stored at address 23.

### Figure 1-3

| | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |
| | | | | | | | | | |
| | | | | | | | | | |

RAM is usually a volatile type of memory, used only for temporary storage. When the computer is turned off, the contents of RAM are erased.

### Secondary Storage

Secondary storage is a type of memory that can hold data for long periods of time—even when there is no power to the computer. Frequently used programs are stored in secondary memory and loaded into main memory as needed. Examples include word processing documents, payroll data, and inventory figures, are saved to secondary storage as well.

The most common type of secondary storage device is the disk drive. A disk drive stores data by magnetically encoding it onto a circular disk. Most computers have a disk drive mounted inside their case. External disk drives, which connect to one of the computer’s communication ports, are also available. External disk drives can be used to back up important data or move data to another computer.

In addition to external disk drives, many types of devices have been created for copying data and for moving it to other computers. For many years floppy disk drives were popular. A floppy disk drive records data onto a small, flexible (“floppy”) disk, which can be removed from the drive. The use of floppy disk drives has declined in recent years, however, in favor of other devices such as USB flash drives. USB flash drives are small devices that plug into the computer’s USB (universal serial bus) port and appear to the system as a disk drive. These drives, which use flash memory to store data, are inexpensive, reliable, and small enough to be carried in your pocket.

Optical devices such as the CD (compact disc) and the DVD (digital versatile disc) are also
