This quote emphasizes what should be clear to anyone who has used freeware: there are no guarantees. In the language of software reuse, the software packages from this site have not been certified except for the ability to compile them on two particular operating systems—in this case a Sun computer running SunOS 4.1.3 that was used for the first edition of the book, and Darwin, the Linux variant used on Apple computers, that was used for the second edition. (The SunOS 4.1 operating system version is also known as Solaris 1.1, which is very different from later versions of Solaris.)

Some of the same issues that we observed in our examination of publicly available analysis tools for measuring C or related language source code files also would have occurred with analysis tools for C++ source code files. The problem would occur when attempting to reuse publicly available software for larger systems other than the one that we discuss in this text.

Although we have not examined in detail the existing software tools mentioned earlier, there is sufficient information to believe that several of them provide sufficient functionality to satisfy our project. Even if the preliminary assessment of the reusable tools’ quality is incorrect, we can use the existence of the tools as a guide in our design. In other words, the question of the quality of the existing reusable software tools can be deferred until the coding phase of the project. We do not need to certify the quality of the tools at this point because they do not affect the design (at this point).

We now turn to the problem of transforming the high-level design represented in Figure 4.24 into a more detailed design that is complete in the sense that the interfaces between system components are well understood and the functionality of each system component is spelled out in sufficient detail. The final design should be sufficiently detailed so that it can be implemented without excessive difficulty.

The first step is to consider the interfaces between different subsystems. There appear to be six subsystems in the complete system; they are listed in Table 4.4.

Recall that before we changed the requirements to use a graphical user interface (GUI), the requirements specified that the user interface be by means of command-line arguments. We will return to this simpler case in the exercises. Since we have illustrated the feasibility of using existing dialog boxes for file input, getting the files seems to be no problem.

However, there is one issue that may occur if the system is to be used in practice. The system requirements specifically noted that the system’s input need not be checked. Thus, we do not have to worry about someone using the system with an executable file as input in this release of the project. The difficulty is that realistic software systems are usually spread

**TABLE 4.4 Set of Subsystems in the Initial Design of Our Continuing Major Software Project**

| No. | Subsystem |
| :--- | :--- |
| 1. | Subsystem for the user interface. |
| 2. | Subsystem for obtaining files and analyzing file types. |
| 3. | Subsystem for passing input files to data collection subsystem. |
| 4. | Subsystem for collecting data for each input file. |
| 5. | Subsystem for sending data to spreadsheet or database. |
| 6. | Spreadsheet or database program. |