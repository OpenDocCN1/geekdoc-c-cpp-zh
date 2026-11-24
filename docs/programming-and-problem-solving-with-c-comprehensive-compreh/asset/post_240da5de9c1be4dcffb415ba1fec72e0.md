
![](img/bd41361c8cd4e736eeb035c1237fbe0f_56_0.png)

In another programming system, you may need to create a new file directory manually and tell the editor to store your code file there. There are too many different C++ programming systems for us to show them all here. You should consult the manual or help screens for your particular system to learn the specifics.

Once you type the application into the editor window, you need to save it (with another menu selection) and then run it. Here's what happens when we try to run the erroneous version of Hello World. A red mark appears in the margin next to the line with the offending name, and the error message, "error: 'Cout' was not declared within this scope" appears on another screen.

![](img/bd41361c8cd4e736eeb035c1237fbe0f_56_1.png)

Every programmer gets these kinds of error messages at some time. Very few of us are perfect typists! Rather than being afraid of seeing such messages, we just come to expect them, and are pleasantly surprised on the rare occasions when we discover that we've entered a long stretch of code without typos. Usually, we enter some code, look it over carefully for mistakes, and run it to see if the computer finds any more. We then use the error messages to help us find remaining typos and fix them. Here's what happens when the application is at last correct:

![](img/bd41361c8cd4e736eeb035c1237fbe0f_56_2.png)

Now we know that the program works as advertised, and we can start changing it. Of the seven lines in this application, the first three and the sixth are general instructions that appear in almost all programs. The braces are a form of punctuation in a C++ application. It is the fifth line that is specific to this problem.

```
//****************************************************
// This program prints Hello World!
//
#include <iostream>
using namespace std;
int main()
{
    cout << "Hello World!";
    return 0;
}
```

Now, let's try making our change, substituting “Universe” for “World”—in two places. We must also change the documentation. Here’s the revised application, with “Universe” substituted for “World”.

```
//****************************************************
// This program prints Hello Universe!
//
#include <iostream>
using namespace std;
int main()
{
    cout << "Hello Universe!";
    return 0;
}
```

![](img/bd41361c8cd4e736eeb035c1237fbe0f_57_0.png)

Is that it? Could it really be as simple as changing one word? Well, actually no. We edited our existing Hello World code file, and when we saved it, we overwrote the existing application, so we no longer have the original code. It’s always a good idea to keep the working version of a program separate from a new version. That way, we have a working baseline to compare against the new version. And if things really go wrong with our modifications, we have a place to go back to, and start over.

To correct this situation, we really should have created a new project, perhaps called HelloUniverse, and copied the code from our existing project into the new one. Then we can edit the fifth line, and save the change without affecting the original.

## Software Maintenance Tips

- 1. Check that the existing code works as claimed.
- 2. Make changes to a copy of the existing code.
- 3. A maintenance task isn’t necessarily complete once the desired functionality has been achieved. Change related aspects of the program to leave clean, consistent code for the next programmer who has to do maintenance.
- 4. Keeping backup copies of code is also useful in developing new programs. Before making any significant change in a program that you're developing, save a copy of the current version so that you can go back to it if necessary.

## QUICK CHECK

- 1.2.1 What is the input and output of a compiler? (p. 11)
- 1.2.2 Which of the following tools translates a C++ program into machine language: editor, operating system, compiler, or assembler? (pp. 10–11)
- 1.2.3 What are the four basic ways of structuring statements in most programming languages? (p. 13)
- 1.2.4 What happens when a program encounters a selection statement during execution? (p. 13)
- 1.2.5 What happens when a program encounters a loop statement during execution? (p. 13)
- 1.2.6 What are subprograms used for? (p. 13)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_58_0.png)

FIGURE 1.8 Basic Components of a Computer

## 1.3 What's Inside the Computer?

You can learn a programming language, including how to write programs and how to run (execute) these programs, without knowing much about computers. But if you know something about the parts of a computer, you can better understand the effect of each instruction in a programming language.

Most computers have six basic components: the memory unit, the arithmetic/logic unit, the control unit, input devices, output devices, and auxiliary storage devices. FIGURE 1.8 is a stylized diagram of the basic components of a computer.

The memory unit is an ordered sequence of storage cells, each capable of holding a piece of data. Each memory cell has a distinct address to which we refer so as to store data into it or retrieve data from it. These storage cells are called memory cells, or memory locations.4 The memory unit holds data (input data or the product of computation) and instructions (programs), as shown in FIGURE 1.9.

Memory unit Internal data storage in a computer.

The part of the computer that follows instructions is called the central processing unit (CPU). The CPU usually has two components. The arithmetic/logic unit (ALU) performs arithmetic operations (addition, subtraction, multiplication, and division) and logical operations (comparing two values). The control unit controls the actions of the other components so that program instructions are executed in the correct order.

Central processing unit (CPU) The part of the computer that executes the instructions (program) stored in memory; made up of the arithmetic/logic unit and the control unit.
Arithmetic/logic unit (ALU) The component of the central processing unit that performs arithmetic and logical operations.
Control unit The component of the central processing unit that controls the actions of the other components so that instructions (the program) are executed in the correct sequence.

For us to use computers, there must be some way of getting data into and out of them. Input/output (I/O) devices accept data to be processed (input) and present data values that have been processed (output). A keyboard is a common input device. Another is a mouse, a pointing device. Trackpads and touch screens are also used as pointing devices. A liquid crystal display (LCD) screen is a common output device, as are printers. Some devices, such as a connection to a computer network, are used for both input and output.

**Input/output (I/O) devices** The parts of the computer that accept data to be processed (input) and present the results of that processing (output).

![](img/bd41361c8cd4e736eeb035c1237fbe0f_60_0.png)

FIGURE 1.9 Memory

For the most part, computers simply move and combine data in memory. The many types of computers differ primarily in the size of their memories, the speed with which data can be recalled, the efficiency with which data can be moved or combined, and limitations on I/O devices.

When a program is executing, the computer proceeds through a series of steps, the fetch-execute cycle:

- 1. The control unit retrieves (fetches) the next coded instruction from memory.
- 2. The instruction is translated into control signals.
- 3. The control signals tell the appropriate unit (arithmetic/logic unit, memory, I/O device) to perform (execute) the instruction.
- 4. The sequence repeats from Step 1.

Computers can have a wide variety of peripheral devices attached to them. An auxiliary storage device, or secondary storage device, holds coded data for the computer until we actually want to use the data. Instead of inputting data every time, we can input it once and have the computer store it onto an auxiliary storage device. Whenever we need to use this data, we can tell the computer to transfer the data from the auxiliary storage device to its memory. An auxiliary storage device therefore serves as both an input device and an output device. Typical auxiliary storage devices are disk drives and flash memory. A disk drive uses a thin disk made out of magnetic material. A read/write head containing an electromagnet travels across the spinning disk, retrieving or recording data in the form of magnetized spots on the surface of the disk. A flash memory is a silicon
