
### Figure 1-5 Memory chips

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_25_0.png)

Most computers have some sort of secondary storage device, either a traditional disk drive or a solid-state drive, mounted inside their case. External storage devices are also available, which connect to one of the computer's communication ports, or plug into a memory slot. External storage devices can be used to create backup copies of important data or to move data to another computer. For example, USB (Universal Serial Bus) drives and SD (Secure Digital) memory cards are small devices that appear in the system as disk drives. They are inexpensive, reliable, and small enough to be carried in your pocket.

Optical devices such as the compact disc (CD) and the digital versatile disc (DVD) are also popular for data storage. Data is not recorded magnetically on an optical disc but is encoded as a series of pits on the disc surface. CD and DVD drives use a laser to detect the pits and thus read the encoded data. Optical discs hold large amounts of data, and because recordable CD and DVD drives are now commonplace, they are good mediums for creating backup copies of data.

## Input Devices

Input is any data the computer collects from people and from other devices. The component that collects the data and sends it to the computer is called an input device. Common input devices are the keyboard, mouse, touchscreen, scanner, microphone, and digital camera. Disk drives and optical drives can also be considered input devices because programs and data are retrieved from them and loaded into the computer's memory.

## Output Devices

Output is any data the computer produces for people or for other devices. It might be a sales report, a list of names, or a graphic image. The data is sent to an output device, which formats and presents it. Common output devices are screens and printers. Storage devices can also be considered output devices because the system sends data to them in order to be saved.

## Software

If a computer is to function, software is not optional. Everything that a computer does, from the time you turn the power switch on until you shut the system down, is under the control of software. There are two general categories of software: system software and application software. Most computer programs clearly fit into one of these two categories. Let's take a closer look at each.

### System Software

The programs that control and manage the basic operations of a computer are generally referred to as **system software**. System software typically includes the following types of programs:

### Operating Systems

An **operating system** is the most fundamental set of programs on a computer. The operating system controls the internal operations of the computer's hardware, manages all the devices connected to the computer, allows data to be saved to and retrieved from storage devices, and allows other programs to run on the computer.

### Utility Programs

A utility program performs a specialized task that enhances the computer's operation or safeguards data. Examples of utility programs are virus scanners, file-compression programs, and data-backup programs.

### Software Development Tools

The software tools that programmers use to create, modify, and test software are referred to as **software development tools**. Assemblers, compilers, and interpreters, which are discussed later in this chapter, are examples of programs that fall into this category.

## Application Software

Programs that make a computer useful for everyday tasks are known as **application software**. These are the programs that people normally spend most of their time running on their computers. Figure 1–1, at the beginning of this chapter, shows screens from two commonly used applications—Microsoft Word, a word processing program, and Microsoft PowerPoint, a presentation program. Some other examples of application software are spreadsheet programs, e-mail programs, Web browsers, and game programs.

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_26_0.png)

## Checkpoint

- 1.1 What is a program?
- 1.2 What is hardware?
- 1.3 List the five major components of a computer system.
- 1.4 What part of the computer actually runs programs?
- 1.5 What part of the computer serves as a work area to store a program and its data while the program is running?
- 1.6 What part of the computer holds data for long periods of time, even when there is no power to the computer?
- 1.7 What part of the computer collects data from people and from other devices?
- 1.8 What part of the computer formats and presents data for people or other devices?
- 1.9 What fundamental set of programs control the internal operations of the computer's hardware?
- 1.10 What do you call a program that performs a specialized task, such as a virus scanner, a file-compression program, or a data-backup program?
- 1.11 Word processing programs, spreadsheet programs, e-mail programs, Web browsers, and game programs belong to what category of software?

## 1.3 How Computers Store Data

### CONCEPT: All data stored in a computer is converted to sequences of 0s and 1s.

A computer's memory is divided into tiny storage locations known as bytes. One byte is enough memory to store only a letter of the alphabet or a small number. In order to do anything meaningful, a computer has to have lots of bytes. Most computers today have millions, or even billions, of bytes of memory.

Each byte is divided into eight smaller storage locations known as bits. The term bit stands for binary digit. Computer scientists usually think of bits as tiny switches that can be either on or off. Bits aren't actual “switches,” however, at least not in the conventional sense. In most computer systems, bits are tiny electrical components that can hold either a positive or a negative charge. Computer scientists think of a positive charge as a switch in the on position and a negative charge as a switch in the off position. Figure 1-6 shows the way that a computer scientist might think of a byte of memory: as a collection of switches that are each flipped to either the on or the off position.

### Figure 1-6 A byte thought of as eight switches

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_27_0.png)

When a piece of data is stored in a byte, the computer sets the eight bits to an on/off pattern that represents the data. For example, the pattern shown on the left in Figure 1-7 shows how the number 77 would be stored in a byte, and the pattern on the right shows how the letter A would be stored in a byte. In a moment, you will see how these patterns are determined.

### Figure 1-7 Bit patterns for the number 77 and the letter A

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_27_1.png)

### Storing Numbers

A bit can be used in a very limited way to represent numbers. Depending on whether the bit is turned on or off, it can represent one of two different values. In computer systems, a bit that is turned off represents the number 0 and a bit that is turned on represents the number 1. This corresponds perfectly to the binary numbering system. In the binary numbering system (or binary, as it is usually called), all numeric values are written as sequences of 0s and 1s. Here is an example of a number that is written in binary:

```
10011101
```

The position of each digit in a binary number has a value assigned to it. Starting with the rightmost digit and moving left, the position values are 2⁰, 2¹, 2², 2³, and so forth, as shown in Figure 1-8. Figure 1-9 shows the same diagram with the position values calculated. Starting with the rightmost digit and moving left, the position values are 1, 2, 4, 8, and so forth.

### Figure 1-8 The values of binary digits as powers of 2

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_28_0.png)

### Figure 1-9 The values of binary digits

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_28_1.png)

To determine the value of a binary number, you simply add up the position values of all the 1s. For example, in the binary number 10011101, the position values of the 1s are 1, 4, 8, 16, and 128. This is shown in Figure 1-10. The sum of all these position values is 157. So, the value of the binary number 10011101 is 157.

### Figure 1-10 Determining the value of 10011101

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_28_2.png)
