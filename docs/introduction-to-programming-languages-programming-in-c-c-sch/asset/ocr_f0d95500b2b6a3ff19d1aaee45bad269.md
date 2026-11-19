# Appendix A

# Basic Computer Architectures and Assembly Language Programming

In this appendix, we first introduce different computer architectures, and discuss how the architectures impact the way we write programs at the assembly language level. We then briefly examine how local variables are allocated on the language stack.

# A.1 Basic computer components and computer architectures

At the highest level, a computer system can be abstracted as consisting of five components: control, datapath, memory, input, and output.

**Control** tells the other components, data path, memory, input, and output devices, what to do according to the instructions of the program. In other words, the control component of a computer decodes instructions and sends the control signals to other components to perform the desired operations.

**Datapath** consists of one instruction register (IR), several data registers, and an arithmetic logic unit (ALU). The data registers buffer the data fetched from memory and the ALU performs basic arithmetic and logic operations on the data stored in registers and possibly in memory. Since all high-level operations are decomposed into basic arithmetic and logic operations, datapath is the component that manipulates data in the required way. Datapath and control are also called the **processor** because they are closely related and are usually implemented on a single chip.

**Memory** stores the instructions (machine language code) and data translated from the programs.

**Input and output components** are the interface between the user and the computer. The input component writes the user's input to memory and the output component reads data from memory and sends them to the user. Keyboard, mouse, and scanner are typical input devices, and screen, printer, and speaker are typical output devices of a computer system.

Figure A.1 shows the five components and their interactions. A typical process is as follows. A computer program is entered through a keyboard and stored in memory. The program is compiled into machine code and stored into the memory. When this program is executed, a single instruction is fetched into the datapath at a time.

For example, assume that an addition instruction

```
add R1, R2, R3 // R1 = R2 + R3
```

is fetched into the IR in the datapath. The control reads the instruction from IR, decodes the instruction, and finds that the instruction is to add the content of register R2 and R3 and to store the result R2+R3 back into register R1. The control then sends proper control signals to the datapath to complete the required operation.