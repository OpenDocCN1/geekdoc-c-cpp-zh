
## Bibliography

Allworth, Steve T. 1981. Introduction To Real-Time Software Design. New York: Springer-Verlag. ISBN 0-387-91175-8.

Bal Sathe, Dhananjay. 1988. Fast Algorithm Determines Priority. EDN (India), September, p. 237.

Comer, Douglas. 1984. Operating System Design, The XINU Approach. Englewood Cliffs, New Jersey: Prentice-Hall. ISBN 0-13-637539-1.

Deitel, Harvey M. and Michael S. Kogan. 1992. The Design Of OS/2. Reading, Massachusetts: Addison-Wesley. ISBN 0-201-54889-5.

Ganssle, Jack G. 1992. The Art of Programming Embedded Systems. San Diego: Academic Press. ISBN 0-122-748808.

Gareau, Jean L. 1998. Embedded x86 Programming: Protected Mode. Embedded Systems Programming, April, p. 80–93.

Halang, Wolfgang A. and Alexander D. Stoyenko. 1991. Constructing Predictable Real Time Systems. Norwell, Massachusetts: Kluwer Academic Publishers Group. ISBN 0-7923-9202-7.

Hunter & Ready. 1986. VRTX Technical Tips. Palo Alto, California: Hunter & Ready.

Hunter & Ready. 1983. Dijkstra Semaphores, Application Note. Palo Alto, California: Hunter & Ready.

Hunter & Ready. 1986. VRTX and Event Flags. Palo Alto, California: Hunter & Ready.

Intel Corporation. 1986. iAPX 86/88, 186/188 User’s Manual: Programmer’s Reference. Santa Clara, California: Intel Corporation.

Kernighan, Brian W. and Dennis M. Ritchie. 1988. The C Programming Language, 2nd edition. Englewood Cliffs, New Jersey: Prentice Hall. ISBN 0-13-110362-8.

Klein, Mark H., Thomas Ralya, Bill Pollak, Ray Harbour Obenza, and Michael Gonzalez. 1993. *A Practitioner's Handbook for Real-Time Analysis: Guide to Rate Monotonic Analysis for Real-Time Systems*. Norwell, Massachusetts: Kluwer Academic Publishers Group. ISBN 0-7923-9361-9.

Laplante, Phillip A. 1992. *Real-Time Systems Design and Analysis, An Engineer's Handbook*. Piscataway, New Jersey: IEEE Computer Society Press. ISBN 0-780-334000.

Lehoczky, John, Lui Sha, and Ye Ding. 1989. The Rate Monotonic Scheduling Algorithm: Exact Characterization and Average Case Behavior. In: *Proceedings of the IEEE Real-Time Systems Symposium*, Los Alamitos, California. Piscataway, New Jersey: IEEE Computer Society, p. 166–171.

Madnick, E. Stuart and John J. Donovan. 1974. *Operating Systems*. New York: McGraw-Hill. ISBN 0-07-039455-5.

Ripps, David L. 1989. *An Implementation Guide To Real-Time Programming*. Englewood Cliffs, New Jersey: Yourdon Press. ISBN 0-13-451873-X.

Savitzky, Stephen R. 1985. *Real-Time Microprocessor Systems*. New York: Van Nostrand Reinhold. ISBN 0-442-28048-3.

Wood, Mike and Tom Barrett. 1990. A Real-Time Primer. *Embedded Systems Programming*, February, p. 20–28.

## Companion CD

This book includes a companion CD and contains a self-extracting executable called uCOSV252.EXE. Because so much room is left on the CD, I decided to also include all the files so that you can browse the CD without having to install anything on your computer.

It is assumed that you have a Microsoft Windows 95, 98, NT, 2000, or XP computer system, running on an 80x86, and Pentium-class, or AMD, processor. You should have at least 10MB of free disk space to install µC/OS-II and its source files on your system.

Insert the companion CD into your CD-ROM drive, and execute the file uCOSV252.EXE, which should be found on the root directory of the CD. The splash screen, shown in Figure F.1, is displayed in the center of your screen.

## Figure F.1 uCOSV252.EXE splash screen.

![](img/48effe1f78ef38c2e815fdb3029fd137_616_0.png)

When you click OK, uCOSV252.EXE displays the screen shown in Figure F.2. Here you are asked to specify the folder (i.e., directory) where you want to install all the files for µC/OS-II. The default is to place the source tree on to your C:\ drive. You can specify other locations.

After making your selection (or if you accept the default location), press the Unzip button. After the file is unzipped, the message shown in Figure F.3 is displayed.

## Figure F.2 Specify which folder.

![](img/48effe1f78ef38c2e815fdb3029fd137_617_0.png)

## Figure F.3 Files unzipped message.

![](img/48effe1f78ef38c2e815fdb3029fd137_617_1.png)

Press the OK button. Microsoft Notepad opens and shows you the contents of the README.TXT file, as shown in Figure F.4. From the File menu, choose close when you are done reading this file.

## Figure F.4 README.TXT.

![](img/48effe1f78ef38c2e815fdb3029fd137_617_2.png)

## F.1 Files and Directories

After the files are installed, your destination hard disk should contain the directories (folders) shown below. In fact, the CD also contains these folders and files.

\SOFTWARE — The main directory from the root where all µC/OS-II-related files are placed.

\SOFTWARE\TO — This directory contains the files for the TO utility (see Appendix D). The source file is TO.C, found in the \SOFTWARE\TO\SOURCE directory. The DOS executable file (TO.EXE) is in the \SOFTWARE\TO\EXE directory. Note that TO requires a file called TO.TBL, which must reside on your root directory. An example of TO.TBL is also found in the \SOFTWARE\TO\EXE directory. You need to move TO.TBL to the root directory to use TO.EXE.

\SOFTWARE\BLOCKS — The main directory where all building blocks are located. With µC/OS-II, I include a building block that handles PC-related functions used by the example code. The source files are PC.C and PC.H, found in the \SOFTWARE\BLOCKS\PC\BC45 directory.

\SOFTWARE\uCOS-II — The main directory where all µC/OS-II files are located.

\SOFTWARE\uCOS-II\DOC — This directory contains documentation files. Specifically, you will find:

- README.TXT — This file is the README file for this release. When you first install µC/OS-II, you should see the contents of this file.
- RevV252.PDF — This file contains the release notes for this release. You will need Adobe Acrobat Reader to view this file.
- NewV252.PDF — This file contains the list of changes to µC/OS-II since the initial release of µC/OS-II (i.e., v2.00). Again, you will need to use Adobe Acrobat Reader.
- QuickRefChartV252-Color.PDF — This file contains a quick reference chart for all the services provided by µC/OS-II. Again, you need to use Adobe Acrobat Reader. After the document is printed, you can either laminate it full size or fold the page in half and have a more compact reference chart.
- TaskAssignmentWorksheet.PDF
- TaskAssignmentWorksheet.XLS — These files allow you to list and organize your tasks. Again, you need to use Adobe Acrobat Reader. The .XLS file is a Microsoft Excel spreadsheet and can be used to create documentation for your application.

\SOFTWARE\uCOS-II\EX1_x86L\BC45 — This directory contains the source code for Example #1 (see Chapter 1), which is intended to run under DOS (or a DOS window under Microsoft Windows). The BC45 directory means that these files assume you have the Borland C/C++ compiler v4.5x. Of course, you could modify these files to use a different compiler if needed. You should find additional sub-directories under the BC45 directory. Each of the following directories contains four files as described below.

\SOURCE — INCLUDES.H — This file is the master include file used by µC/OS-II and the test code.

OS_CFG.H — This file is the µC/OS-II configuration file, which specifies which services you want to enable, how many tasks your application can have, and more.

TEST.C — This file is the test code for Example #1.

TEST.LNK — This file is the Turbo Assembler linker-command file and specifies which object files and libraries are used to make the final executable, TEST.EXE.

\TEST — MAKETEST.BAT is a DOS batch file that you need to execute to build the code for Example #1. MAKETEST.BAT assumes that you have the Borland MAKE utility present on your C: drive and in the C:\BC45\BIN directory. If your compiler is located in a different directory, you need to edit MAKETEST.BAT accordingly.

TEST.MAK — This file is a makefile that allows you to build the DOS executable TEST.EXE. TEST.MAK contains all the compiler, assembler, and linker commands to build TEST.EXE.

TEST.EXE — This file is the DOS executable for Example #1 that I built using my tools. You can execute this file in a DOS window under Microsoft Windows 95, 98, ME, NT, 2000, or XP.

TEST.MAP — This file is the linker MAP file.

\SOFTWARE\uCOS-II\EX2_x86L\BC45 — This directory contains the source code for Example #2 (see Chapter 1), which is intended to run under DOS (or a DOS window under Microsoft Windows). This directory is laid out exactly the same as EX1_x86L described previously. In other words, it contains files with identical names except that their contents are different.

\SOFTWARE\uCOS-II\EX3_x86L\BC45 — This directory contains the source code for Example #3 (see Chapter 1), which is intended to run under DOS (or a DOS window under Microsoft Windows). This directory is laid out exactly the same as EX1_x86L described previously. In other words, it contains files with identical names except that their contents are different.

\SOFTWARE\uCOS-II\EX4_x86L.FP\BC45 — This directory contains the source code for Example #4 (see Chapter 1), which is intended to run under DOS (or a DOS window under Microsoft Windows). This directory is laid out exactly the same as EX1_x86L described previously. In other words, it contains files with identical names except that their contents are different.

\SOFTWARE\uCOS-II\x86L\BC45 — This directory contains the source code for the processor-dependent code (also known as the port) of µC/OS-II for an 80x86 processor running in real-mode and compiled for the large model using the Borland C/C++ v4.5x compiler. This port also contains code to allow you to reentrantly use the floating-point emulation library provided with the Borland tools.

OS_CPU_A.ASM — This file contains the assembly language functions for the port. Specifically, this file contains OSStartHighRdy(), OSCtxSw(), OSIntCtxSw(), and OSTickISR().

OS_CPU_C.C — This file contains the C functions for the port.

OS_CPU.H — This file contains the C header for the port.

\SOFTWARE\uCOS-II\x86L-FP\BC45 — This directory contains the source code for the processor-dependent code (also known as the port) of µC/OS-II for an 80x86 processor running in real-mode and compiled for the large model using the Borland C/C++ v4.5x compiler. This port also makes use of the 80x86 processors that are equipped with a floating-point unit (FPU). In other words, tasks are able to use the FPU, and µC/OS-II saves the FPU registers during a context switch.
