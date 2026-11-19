
## Mouse

A mouse is a pointing device. It is used to move a graphical pointer (usually in the shape of an arrow) called a cursor around the screen or to click on-screen objects (such as a button) to trigger them to perform an action.

## Monitor

The monitor displays information (text and graphics). The screen resolution and dot pitch determine the quality of the display.

The screen resolution specifies the number of pixels in horizontal and vertical dimensions of the display device. Pixels (short for “picture elements”) are tiny dots that form an image on the screen. A common resolution for a 17-inch screen, for example, is 1,024 pixels wide and 768 pixels high. The resolution can be set manually. The higher the resolution, the sharper and clearer the image.

The dot pitch is the amount of space between pixels, measured in millimeters. The smaller the dot pitch, the sharper the display.

## 1.2.6 Communication Devices

Computers can be networked through communication devices, such as a dial-up modem (modulator/demodulator), a DSL or cable modem, a wired network interface card, or a wireless adapter.

- A dial-up modem uses a phone line and can transfer data at speeds up to 56,000 bps (bits per second).
- A digital subscriber line (DSL) connection also uses a standard phone line, but it can transfer data 20 times faster than a standard dial-up modem.
- A cable modem uses the cable TV line maintained by the cable company and is generally faster than DSL.
- A network interface card (NIC) is a device that connects a computer to a local area network (LAN), as shown in Figure 1.7. LANs are commonly used in universities, businesses, and government agencies. A high-speed NIC called 1000BaseT can transfer data at 1,000 million bits per second (mbps).
- Wireless networking is now extremely popular in homes, businesses, and schools. Every laptop computer sold today is equipped with a wireless adapter that enables the computer to connect to a local area network and the Internet.

> Answers to Check Points are on the Companion Website.

- 1.1 Define the terms hardware and software.
- 1.2 List five major hardware components of a computer.
- 1.3 What does the acronym “CPU” stand for?
- 1.4 What unit is used to measure CPU speed?
- 1.5 What is a bit? What is a byte?
- 1.6 What is memory used for? What does RAM stand for? Why is memory called RAM?
- 1.7 What unit is used to measure memory size?
- 1.8 What unit is used to measure disk size?
- 1.9 What is the primary difference between memory and a storage device?

![](img/a3e51f581794c1a71fc8822a36605679_33_0.png)

FIGURE 1.7 A local area network connects computers in proximity to each other.

## 1.3 Programming Languages

*Computer programs, known as software, are instructions that tell a computer what to do.*

Computers do not understand human languages; so programs must be written in languages computers can understand. There are hundreds of programming languages, developed to make the programming process easier for people. However, all programs must be converted into the instructions the computer can execute.

### 1.3.1 Machine Language

A computer's native language, which differs among different types of computers, is its machine language—a set of built-in primitive instructions. These instructions are in the form of binary code, so if you want to give a computer an instruction in its native language, you have to enter the instruction as binary code. For example, to add two numbers, you might have to write an instruction in binary code, as follows:

```
1101101010011010
```

### 1.3.2 Assembly Language

Programming in machine language is a tedious process. Moreover, programs written in machine language are very difficult to read and modify. For this reason, assembly language was created in the early days of computing as an alternative to machine languages. Assembly language uses a short descriptive word, known as a mnemonic, to represent each of the machine-language instructions. For example, the mnemonic add typically means to add numbers and sub means to subtract numbers. To add the numbers 2 and 3 and get the result, you might write an instruction in assembly language code like this:

```
add 2, 3, result
```

Assembly languages were developed to make programming easier. However, because the computer cannot execute assembly language, another program—called an assembler—is used to translate assembly-language programs into machine code, as shown in Figure 1.8.

![](img/a3e51f581794c1a71fc8822a36605679_34_0.png)

FIGURE 1.8 An assembler translates assembly-language instructions into machine code.

Writing code in assembly language is easier than in machine language. However, it is still tedious to write code in assembly language. An instruction in assembly language essentially corresponds to an instruction in machine code. Writing in assembly requires that you know how the CPU works. Assembly language is referred to as a low-level language, because assembly language is close in nature to machine language and is machine dependent.

### 1.3.3 High-Level Language

In the 1950s, a new generation of programming languages known as high-level languages emerged. They are platform-independent, which means that you can write a program in a high-level language and run it in different types of machines. High-level languages are English-like and easy to learn and use. The instructions in a high-level programming language are called statements. Here, for example, is a high-level language statement that computes the area of a circle with a radius of 5:

```
area = 5 * 5 * 3.1415
```

There are many high-level programming languages, and each was designed for a specific purpose. Table 1.1 lists some popular ones.

A program written in a high-level language is called a source program or source code. Because a computer cannot execute a source program, a source program must be translated into machine code for execution. The translation can be done using another programming tool called an interpreter or compiler.

An interpreter reads one statement from the source code, translates it to the machine code or virtual machine code, and then executes it immediately, as shown in Figure 1.9a. Note that a statement from the source code may be translated into several machine instructions.

A compiler translates the entire source code into a machine-code file, and the machine-code file is then executed, as shown in Figure 1.9b.

- 1.13 What is a high-level programming language?
- 1.14 What is a source program?
- 1.15 What is an interpreter?
- 1.16 What is a compiler?
- 1.17 What is the difference between an interpreted language and a compiled language?

### TABLE 1.1 Popular High-Level Programming Languages

| Language | Description |
| :--- | :--- |
| Ada | Named for Ada Lovelace, who worked on mechanical general-purpose computers. The Ada language was developed for the Department of Defense and is used mainly in defense projects. |
| BASIC | Beginner's All-purpose Symbolic Instruction Code. It was designed to be learned and used easily by beginners. |
| C | Developed at Bell Laboratories. C combines the power of an assembly language with the ease of use and portability of a high-level language. |
| C++ | C++ is an object-oriented language, based on C. |
| C# | Pronounced "C Sharp." It is a hybrid of Java and C++ and was developed by Microsoft. |
| COBOL | Common Business Oriented Language. It is used for business applications. |
| FORTRAN | Formula Translation. It is popular for scientific and mathematical applications. |
| Java | Developed by Sun Microsystems, now part of Oracle. It is widely used for developing platform-independent Internet applications. |
| Pascal | Named for Blaise Pascal, who pioneered calculating machines in the seventeenth century. It is a simple, structured, general-purpose language primarily used for teaching programming. |
| Python | A simple general-purpose scripting language good for writing short programs. |
| Visual Basic | Visual Basic was developed by Microsoft and it enables the programmers to rapidly develop graphical user interfaces. |

![](img/a3e51f581794c1a71fc8822a36605679_35_0.png)

![](img/a3e51f581794c1a71fc8822a36605679_35_1.png)

FIGURE 1.9 (a) An interpreter translates and executes a program one statement at a time. (b) A compiler translates the entire source program into a machine-language file for execution.
