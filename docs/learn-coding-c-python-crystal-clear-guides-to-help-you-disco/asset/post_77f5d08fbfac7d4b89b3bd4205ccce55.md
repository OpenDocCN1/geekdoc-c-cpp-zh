
## Keep Coding

![](img/e4c13757d4e90165bf028d9da386af01_141_0.png)

> "First, solve the problem. Then, write the code."
> – John Johnson (Developer and author)

By now you will have a basic understanding of how code works, and you can apply both Python and C++ to create games, tools and interactive scripts. Even so, your journey as a coder has only just begun, so in this section you'll find some fun and interesting code projects to help get you started.

In here, you'll discover code that creates ASCII art animations, interconnecting variables between the OS and code, retro coding on an emulated 80s computer and code that can keep track of the International Space Station as it orbits the earth.

You'll also find a collection of common pitfalls to look out for, plus how to avoid them. From there, it's up to you and your imagination as to where to go next.

- 142 Passing Variables to Python
- 144 Retro Coding
- 146 Text Animations
- 148 Creating a Loading Screen
- 150 Tracking the ISS with Python
- 154 Using Text Files for Animation
- 156 Common Coding Mistakes
- 158 Python Beginner's Mistakes
- 160 C++ Beginner's Mistakes

## Passing Variables to Python

Here's an interesting coding tutorial: how to pass a system variable to Python. By this we mean, if you create a variable within a Windows batch file or Linux Bash script, then you're able to use that same variable from inside Python.

### THE WINDOWS WAY

The two systems use slightly different ways to accomplish the same task; Windows is slightly easier (by a single command) so we'll start with that.

### STEP 1

Let's begin by creating a sample folder within your Python directory; call it batpy, for example. Within the batpy folder, create a new text file and enter the following:

```
@echo off
set /p name=What is your name?
echo Let's try and pass this to a Python script...
python batpy1.py
echo It worked!!
```

![](img/e4c13757d4e90165bf028d9da386af01_143_0.png)

### STEP 2

We won't go into the intricacies of Windows batch files here. Suffice to say this code will ask for a user's name, store the name as a variable called name, display a message, then open the Python code we're about to create. We need to save the file as a batch file, click File > Save As, call it batpy1.bat and set Save As Type as All Files.

![](img/e4c13757d4e90165bf028d9da386af01_143_1.png)

### STEP 3

Now open Python and create a New File. Enter the following code:

```
import os
n = os.environ['name']
print("Your name is... ", n)
```

![](img/e4c13757d4e90165bf028d9da386af01_143_2.png)

### STEP 4

Here we're using the OS module that will utilise the system variables. When we create a variable in a batch file, (or Bash script) we're storing the contents of the variable as a system variable. In Python, we're passing n as the variable content of the command os.environ. Os.environ is calling the system variable 'name', which we created in the batch file. Save the code as batpy1.py.

![](img/e4c13757d4e90165bf028d9da386af01_143_3.png)

### STEP 5

To recap: we have a batch file called batpy1.bat, which asks the user their name and stores the info as a system variable called name. It'll then print to the screen a message, then run the Python code, and finally print "It worked!!". The Python code, called batpy1.py, uses the OS module to call os.environ['name'], stored as n. It'll then print the value of n after a message.

![](img/e4c13757d4e90165bf028d9da386af01_144_0.png)

### STEP 6

Drop into a Windows command prompt and navigate to the folder Batpy. To run a Windows batch file, simply enter the command:
batpy1.bat
Enter your name as instructed and the reply will be passed to Python, then back to the batch file to end.

![](img/e4c13757d4e90165bf028d9da386af01_144_1.png)

### THE LINUX WAY

Linux’s version of passing variables to Python is slightly different, just because it’s Linux! It’s easy, though, and here’s how it’s done.

### STEP 1

Start by opening your favourite Linux text editor, and entering the following:
#!/bin/bash
echo -n "Hello, what is your name? "
read firstname
export firstname
python3 ./batpy1.py
echo
echo
echo -n "It worked!!!"
echo

![](img/e4c13757d4e90165bf028d9da386af01_144_2.png)

### STEP 2

Drop into a Terminal session and make a new directory called batpy (mkdir batpy). Save the Bash script as batpy.sh, and from the Terminal enable the script as executable with: chmod +x batpy.sh.

![](img/e4c13757d4e90165bf028d9da386af01_144_3.png)

### STEP 3

Now create a new Python file, and enter the following:
import os
n = os.environ['firstname']
print("Your name is... ", n)
Save the Python code as batpy1.py.

![](img/e4c13757d4e90165bf028d9da386af01_144_4.png)

### STEP 4

Back in the Terminal, enter: ./batpy.sh to run the Bash script. As you can see, the results are the same as in Windows. The major differences are making the Bash script executable, and adding the export firstname command to the Bash file. In Linux, you need to export system variables before they can be accessed by the subsystem, in this case the Python code.

![](img/e4c13757d4e90165bf028d9da386af01_144_5.png)

## Retro Coding

There's a school of thought on the Internet, that to master the foundations of good coding skills you need to have some experience of how code was written in the past. In the past is a bit of a loose term, but mostly, it means coding from the 80s.

### THE GOLDEN ERA OF CODE

![](img/e4c13757d4e90165bf028d9da386af01_145_0.png)

While it may seem a little counterproductive to learn how to code in a language that's virtually obsolete, there are some surprising benefits to getting your hands dirty with a bit of retro coding. Firstly, learning old code will help you build the structure of code as, regardless of whether it is a language that was developed yesterday, or forty years ago, code still demands strict discipline to work correctly. Secondly, everyday coding elements such as loops, sub routines and so on are a great visual aid to learn in older code, especially BASIC. Lastly, it's simply good fun.

### GOING BASIC

The easiest retro language to play around with is, without doubt, BASIC. Developed back in the mid-sixties, BASIC (Beginner's All-Purpose Symbolic Instruction Code) is a high-level programming language whose design was geared toward ease of use. In a time when computers were beginning to become more accessible, designers John Kemeny and Thomas Kurtz needed a language that students could get to grips with, quickly and easily. Think of BASIC as a distant relation to Python.

![](img/e4c13757d4e90165bf028d9da386af01_145_1.png)

### THE BEEB

![](img/e4c13757d4e90165bf028d9da386af01_145_2.png)

The problem with BASIC is that there were so many different versions available, across multiple 8-bit platforms, with each having its own unique elements on top of the core BASIC functions. The BASIC that was packaged with the Commodore 64 was different to that on the ZX Spectrum, or the Atari home computers, due to the differing hardware of each system. However, it's widely recognised that one of the 'best', and possibly most utilised, form of BASIC from the 80s was that of BBC BASIC.

BBC BASIC was used on the Acorn BBC Micro range of computers, utilising the MOS 6502-based processor technologies. It was one of the quickest examples of BASIC and, thanks to an inline assembler, it was also capable of allowing the developers of the time to write code for different processor types, such as the Zilog Z80 – a CPU present in the ZX Spectrum, as well as many arcade machines.

The BBC Micro was designed and built by Acorn Computers – a company that is historically responsible for the creation of the ARM CPU - the processor that's used in virtually every Android phone and tablet, as well as smart TVs, set top boxes and so on. The BBC Micro was born in a time when the UK government was looking for a countrywide computer platform to be used throughout education. Different companies bid, but it was the BBC's Computer Literacy Project (the BBC Micro) that was chosen, due to its ruggedness, upgradability, and potential for education. As a result, the BBC Micro, or the Beeb as it's affectionately known, became the dominant educational computer throughout the 80s.

### BEEBEM

Naturally, you could scour eBay and look for a working BBC Micro to play around on, and it'll be a lot of fun. However, for the sake of playing around with some retro code, we'll use one of the best BBC Micro emulators available: BeebEm.

BeebEm was originally developed for UNIX in 1994 by Dave Gilbert and later ported to Windows. It is now developed by Mike Wyatt and Jon Welch, who maintain the Mac port of the emulator, and is therefore available for Windows 10, Linux and macOS, as well as other platforms.

If you're using Windows 10, simply navigate to http://www.mkw.me.uk/beebem/index.html, and download the BeebEM414.exe that's displayed in the main screen.
