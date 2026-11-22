
## Overview of Computers and Programming

### CHAPTER OBJECTIVES

- To learn about the different categories of computers
- To understand the role of each component in a computer
- To understand the purpose of an operating system
- To learn the differences between machine language, assembly language, and higher-level languages
- To understand what processes are required to run a C program
- To learn how to solve a programming problem in a careful, disciplined way
- To understand and appreciate ethical issues related to the use of computers and programming

computer a machine that can receive, store, transform, and output data of all kinds

In developed countries, life in the twenty-first century is conducted in a veritable sea of computers. From the coffeepot that turns itself on to brew your morning coffee to the microwave that cooks your breakfast to the automobile that you drive to work to the automated teller machine you stop by for cash, virtually every aspect of your life depends on computers. These machines which receive, store, process, and output information can deal with data of all kinds: numbers, text, images, graphics, and sound, to name a few.

The computer programmer's role in this technology is essential; without a list of instructions to follow, the computer is virtually useless. Programming languages allow us to write those programs and thus to communicate with computers.

You are about to begin the study of computer science using one of the most versatile programming languages available today: the C language. This chapter introduces you to the computer and its components and to the major categories of programming languages. It discusses how C programs are processed by a computer. It also describes a systematic approach to solving programming problems called the software development method and shows you how to apply it.

## 1.1 Electronic Computers Then and Now

In our everyday life, we come in contact with computers frequently, some of us using computers for creating presentations and other documents, tabulating data in spreadsheets, or even having studied programming in high school. But it wasn't always this way. Not so long ago, most people considered computers to be mysterious devices whose secrets were known only by a few computer wizards.

The first electronic computer was built in the late 1930s by Dr. John Atanasoff and Clifford Berry at Iowa State University. Atanasoff designed his computer to assist graduate students in nuclear physics with their mathematical computations.

The first large-scale, general-purpose electronic digital computer, called the ENIAC, was completed in 1946 at the University of Pennsylvania with funding from the U.S. Army. Weighing 30 tons and occupying a 30-by-50-foot space, the ENIAC was used to compute ballistics tables, predict the weather, and make atomic energy calculations.

These early computers used vacuum tubes as their basic electronic component. Technological advances in the design and manufacture of electronic components led to new generations of computers that were considerably smaller, faster, and less expensive than previous ones.

### FIGURE 1.1

The Intel® Core™ i7 processor chip contains the full circuitry of a central processing unit in an integrated circuit whose small size and low power requirements make it suitable for use in mobile internet devices. (Intel Corporation Pressroom Photo Archives)

![](img/e2e5ec857f54673e4aa2136a3f11f564_35_0.png)

computer chip (processor chip) a silicon chip containing the circuitry for a computer processor

Using today's technology, the entire circuitry of a computer processor can be packaged in a single electronic component called a computer or processor chip (Fig. 1.1), which is less than one-fourth the size of a standard postage stamp. Their affordability and small size enable computer chips to be installed in watches, cellphones, GPS systems, cameras, home appliances, automobiles, and, of course, computers. Today, a common sight in offices and homes is a personal computer, which can cost less than $500 and sit on a desk (Fig. 1.2a) and yet has as much computational power as one that 40 years ago cost more than $100,000 and filled a 9-by-12-foot room. Even smaller computers can fit inside a briefcase or purse (Fig. 1.2b, c) or your hand (Fig. 1.2d). Modern computers are categorized according to their size and performance. Personal computers, shown in Fig. 1.2, are used by a single person at a time. Large real-time transaction processing systems, such as ATMs and other banking networks, and corporate reservations systems for motels, airlines, and rental cars use mainframes, very powerful and reliable computers. The largest capacity and fastest computers are called supercomputers and are used by research laboratories and in computationally intensive applications such as weather forecasting.

### FIGURE 1.2

(a) Desktop Computer, iMac. (© Hugh Threlfall/Alamy). (b) Hewlett Packard Laptop. (© Hewlett-Packard Company). (c) iPad. (© D. Hurst/Alamy). (d) Android phone, LG Thrill 4G. (© Handout/MCT/Newcom).

![](img/e2e5ec857f54673e4aa2136a3f11f564_36_0.png)

![](img/e2e5ec857f54673e4aa2136a3f11f564_36_1.png)

![](img/e2e5ec857f54673e4aa2136a3f11f564_36_2.png)

![](img/e2e5ec857f54673e4aa2136a3f11f564_36_3.png)

- **hardware** the actual computer equipment
- **software** the set of programs associated with a computer
- **program** a list of instructions that enables a computer to perform a specific task
- **binary number** a number whose digits are 0 and 1

The elements of a computer system fall into two major categories: hardware and software. **Hardware** is the equipment used to perform the necessary computations and includes the central processing unit (CPU), monitor, keyboard, mouse, printer, and speakers. **Software** consists of the **programs** that enable us to solve problems with a computer by providing it with lists of instructions to perform.

Programming a computer has undergone significant changes over the years. Initially, the task was very difficult, requiring programmers to write their program instructions as long **binary numbers** (sequences of 0s and 1s). High-level programming languages such as C make programming much easier.

### EXERCISES FOR SECTION 1.1
Self-Check

- 1. Is a computer program a piece of hardware or is it software?
- 2. For what applications are mainframes used?

## 1.2 Computer Hardware

Despite significant variations in cost, size, and capabilities, modern computers resemble one another in many basic ways. Essentially, most consist of the following components:

- Main memory
- Secondary memory, which includes storage devices such as hard disks, CDs, DVDs, and flash drives
- Central processing unit
- Input devices, such as keyboards, mice, touchpads, touch screens, scanners, joysticks, and microphones
- Output devices, such as screens, printers, and speakers

Figure 1.3 shows how these components interact in a computer, with the arrows pointing in the direction of information flow. The program must first be transferred from secondary storage to main memory before it can be executed. Normally, the person using a program (the program user) must supply some data to be processed. These data are entered through an input device and are stored in the computer's main memory, where they can be accessed and manipulated by the central processing unit. The results of this manipulation are then stored back in main memory. Finally, the information in main memory can be displayed through an output device. In the remainder of this section, we describe these components in more detail.

### Memory

Memory is an essential component in any computer. Let's look at what it consists of and how the computer works with it.

### FIGURE 1.3
Components of a Computer

![](img/e2e5ec857f54673e4aa2136a3f11f564_38_0.png)

- **memory cell**: an individual storage location in memory
- **address of a memory cell**: the relative position of a memory cell in the computer’s memory
- **contents of a memory cell**: the information stored in a memory cell, either a program instruction or data
- **stored program concept**: a computer’s ability to store program instructions in main memory for execution

**Anatomy of Memory** Imagine the memory of a computer as an ordered sequence of storage locations called **memory cells** (Fig. 1.4). To store and access information, the computer must have some way of identifying the individual memory cells. Therefore, each memory cell has a unique **address** that indicates its relative position in memory. Figure 1.4 shows a computer memory consisting of 1000 memory cells with addresses 0 through 999. Most computers, however, have millions of individual memory cells, each with its own address.

The data stored in a memory cell are called the **contents** of the cell. Every memory cell always has some contents, although we may have no idea what they are. In Fig. 1.4, the contents of memory cell 3 are the number - 26 and the contents of memory cell 4 are the letter H.

Although not shown in Fig. 1.4, a memory cell can also contain a program instruction. The ability to store programs as well as data is called the **stored program concept**. A program’s instructions must be stored in main memory before they can be executed. We can change the computer’s operation by storing a different program in memory.
