
When there isn't enough physical memory, the system tries to accommodate the process by moving portions of it to the hard disk. When the portion of the process that was moved to hard disk is needed again, it is returned to physical memory. This procedure, called paging, allows the system to provide multitasking capabilities, even with limited physical memory. Another aspect of virtual memory is called swap, whereby the kernel identifies the least-busy process or a process that does not require immediate execution. The kernel then moves the entire process out of RAM to the hard drive until it is needed again, at which point it can be run from the hard drive or from physical RAM. The difference between the two is that paging moves only part of the process to the hard drive, while swapping moves the entire process to hard drive space. The segment of the hard drive used for virtual memory is called the swap space in unix, a term you will want to remember as you move through this book. Running out of swap space can cause significant problems, up to and including system failure, so always be sure you have sufficient swap space. Whenever swapping occurs, you pay a heavy price in significantly decreased performance, because disks are appreciably slower than physical RAM. You can avoid swapping by ensuring that you have an adequate amount of physical RAM for the system.

## Shells

The shell is a command line interpreter that enables the user to interact with the operating system. A shell provides the next level of functionality for the system; it is what you use directly to administer and run the system. The shell you use will greatly affect the way you work. The original unix shells have been heavily modified into many different types of shells over the years, all with some unique feature that the creator(s) felt was lacking in other shells. There are three major shells available on most systems: the Bourne shell (also called sh), the C shell (csh), and the Korn shell (ksh). The shell is used almost exclusively via the command line, a text-based mechanism by which the user interacts with the system. The Bourne shell (also simply called Shell) was the first shell for unix. It is still the most widely available shell on Unix systems, providing a language with which to script programs and basic user functionality to call other programs. Shell is good for everyday use and is especially good for shell scripting because its scripts are very portable (they work in other Unix versions' Bourne shells). The only problem with the Bourne shell is that it has fewer features for user interaction than some of the more modern shells.

The C shell is another popular shell commonly available on unix systems. This shell, from the University of California at Berkeley, was created to address some of the shortcomings of the Bourne shell and to resemble the C language (which is what unix is built on). Job control features and the capability to alias commands make this shell much easier for user interaction. The C shell had some early quirks when dealing with scripting and is often regarded as less robust than the Bourne shell for creating shell scripts. The quirks were eventually fixed, but the C shell still has slight variations, resulting from different implementations based on which entity (commercial provider or other resource) is providing the shell. The Korn shell was created by David Korn to address the Bourne shell's user-interaction issues and to deal with the shortcomings of the C shell's scripting quirks. The Korn shell adds some functionality that neither the Bourne or C shell has while incorporating the strong points of each shell. The only drawback to the Korn shell is that it requires a license, so its adoption is not as widespread as that of the other two.

These are by no means the only shells available. Here's a list of some of the many shells available for the

## Different unix systems:

- sh (also known as the Bourne shell)
- PDKSH (Public Domain Korn shell)
- bash (Bourne Again Shell a revamped version of Bourne shell)
- Z shell
- TCSH (TENEX C shell)

## UNIX FUNDAMENTALS

The unix operating system was created more than 30 years ago by a group of researchers at AT&T's Bell Laboratories. During the three decades of constant development that have followed, unix has found a home in many places, from the universal mainframe to home computers to the smallest of embedded devices. This chapter provides a brief overview of the history of unix, discusses some of the differences among the many unix systems in use today and covers the fundamental concepts of the basic unix operating system.

## BRIEF HISTORY

### 1965
Bell Telephone Laboratories joins with Massachusetts Institute of Technology and General Electric Company in the development effort for the new operating system, Multics, which would provide multiuser, multitasking and multilevel (hierarchical) file system, among its many forward-looking features.

### 1969
AT&T was unhappy with the progress and drops out of the Multics project. Some of the Bell Labs programmers who had worked on this project, Ken Thompson, Dennis Ritchie designed and implemented the first version of the unix File System on a PDP-7 along with a few utilities. It was given the name unix by Brian Kernighan as a pun on Multics.

### 1970, Jan 1
time zero for unix.

### 1971
The system now runs on a PDP-11, with 16Kbytes of memory, including 8Kbytes for user programs and a 512Kbyte disk. Its first real use is as a text processing tool for the patent department at Bell Labs. That utilization justified further research and development by the programming group. unix caught on among programmers because it was designed with these features:

- Programmers Environment.
- Simple User Interface.
- Simple Utilities that can be combined to perform powerful functions.
- Hierarchical File System.
- Simple Interface to devices consistent with file format.
- Multiuser, Multitasking System.
- Architecture Independent and Transparent to the user.

### 1973
unix is rewritten in C, a new language developed by Dennis Ritchie. Being written in this high-level language greatly decreased the effort needed to port it to new machines.

### 1974
Thompson and Ritchie publish a paper in the Communications of the ACM describing the new unix OS. This generates enthusiasm in the Academic community which sees a potentially great teaching tool for studying programming systems development. Since AT&T is prevented from marketing the product due to the 1956 Consent Decree they license it to Universities for educational purposes and to commercial entities.

### 1977
There are now about 500 unix sites world-wide.

### 1980
BSD 4.1 (Berkeley Software Development)

### 1983
SunOS, BSD 4.2, SysV

### 1984
There are now about 100,000 unix sites running on many different hardware platforms, of vastly different capabilities.

### 1988
AT&T and Sun Microsystems jointly develop System V Release 4 (SVR4). This will later be developed into Unix Ware and Solaris 2.

### 1993
Novell buys unix from AT&T

### 1994
Novell gives the name “UNIX” to X/OPEN

### 1995
Santa Cruz Operations buys UnixWare from Novell. Santa Cruz Operations and Hewlett-Packard announce that they will jointly develop a 64-bit version of unix.

### 1996
International Data Corporation forecasts that in 1997 there will be 3 million unix systems shipped world-wide.

Unix no longer is an acronym for anything but it is derived from the UNIXS acronym. Unix developers and users use a lot of acronyms to identify things in the system and for commands.

## UNIX VERSIONS

In the early days unix was made available as source code rather than in the typical binary form. This made it easier for others to modify the code to meet their needs, and it resulted in forks in the code, meaning that there are now many disparate versions (also known as flavors).

Source code represents the internal workings of a program, specifying line by line how a program or application operates. Access to source code makes it easier to understand what is occurring in the program and allows for easier modification of the program. Most commercial programs are distributed in binary form, meaning they are ready to be run, but the internal lines of code are not readable by people.

There are many different versions of unix, although they share common similarities. The most popular varieties of unix are Sun Solaris, GNU/Linux, and MacOS X. In the School/ colleges, people use Solaris on servers and workstations, and Fedora Linux on the servers and desktop PCs.

There are primarily two base versions of unix available: AT&T System V and Berkeley Software Distribution (BSD). The vast majority of all unix flavors are built on one of these two versions. The primary differences between the two are the utilities available and the implementations of the file structure. Most of the unix flavors incorporate features from each base version; some include the System V version utilities in /usr/bin and the BSD version in /usr/ucb/bin, for example, so that you have the choice of using a utility with which you are comfortable. This arrangement is indicative of the unix way of providing the flexibility to do things in different ways.

The various versions of unix systems provide the user the power of choice: you can select the flavor that best matches your needs or system requirements. This ability to choose is considered by many as a strength, although some see it as a weakness in that these slightly differing versions and flavors create some incompatibilities (in the implementation, commands, communications or methods, for example).

There is no “true” version of unix or one that is more official than others; there are just different implementations. Linux, for example, is a variant of unix that was built from the ground up as a free unix-like alternative to the expensive commercial unix versions available when Linux was first created in 1991. Here are some of the more popular flavors of unix available:
