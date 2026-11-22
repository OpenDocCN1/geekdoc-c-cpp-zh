pops up in Microsoft Windows 7 when you left-click on the Start icon and then left-click on Computer. You can view the directories of the hard drive (C:), backup drive (F:), optical drive (D:), or flash drive (E:) by double-clicking the appropriate icon.

# Application Software

+   - **application** software used for a specific task, such as word processing, accounting, database management, playing a game, or checking the weather forecast
+   - **install** make an application available on a computer by copying it to the computer's hard drive

**Application** programs are developed to assist a computer user in accomplishing specific tasks. For example, a word-processing application such as Microsoft Word or OpenOffice.org Writer helps to create a document, a spreadsheet application such as Microsoft Office Excel helps to automate tedious numerical calculations and to generate charts that depict data, and a database management application such as Microsoft Office Access or Oracle assists in data storage and quick keyword-based access to large collections of records.

Computer users typically purchase application software by downloading files from the Internet and **install** the software by following on-screen directions that copy the programs to the hard disk. When buying software, you must always check that the program you are purchasing is compatible with both the operating system and the computer hardware you plan to use. We have already discussed some of the differences among operating systems; now we will investigate the different languages understood by different processors.

# Computer Languages

+   - **machine language** binary number codes understood by a specific CPU
+   - **assembly language** mnemonic codes that correspond to machine language instructions
+   - **high-level language** machine-independent programming language that combines algebraic expressions and English symbols

Developing new software requires writing lists of instructions for a computer to execute. However, software developers rarely write in the language directly understood by a processor, since this machine language is a collection of binary numbers. Another drawback of machine language is that it is not standardized: There is a different machine language for every type of CPU. This same drawback also applies to the somewhat more readable assembly language, a language in which computer operations are represented by mnemonic codes rather than binary numbers and variables can be given names rather than binary memory addresses. Table 1.2 shows a tiny machine language program fragment that adds two numbers and the equivalent fragment in assembly language. Notice that each assembly language instruction corresponds to exactly one machine instruction: The assembly language memory cells labeled A and B are space for variables; they are not instructions. The symbol ? indicates that we do not know the contents of the memory cells with addresses 00000101 and 00000110.

To write programs that are independent of the processor on which they will be executed, software designers use high-level languages that combine algebraic expressions and symbols taken from English. For example, the machine/assembly