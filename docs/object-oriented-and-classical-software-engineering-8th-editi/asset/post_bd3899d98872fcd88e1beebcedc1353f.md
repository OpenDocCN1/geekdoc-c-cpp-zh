
## 8.13.1 Portable System Software

Instead of forbidding all implementation-dependent aspects, which would prevent almost all system software from being implemented, a better technique is to isolate any necessary implementation-dependent pieces. An example of this technique is the way the original UNIX operating system was constructed [Johnson and Ritchie, 1978]. About 9000 lines of the operating system were implemented in C. The remaining 1000 lines constituted the kernel. The kernel was implemented in assembler and had to be reimplemented for each implementation. About 1000 lines of the C code consisted of device drivers; this code, too, had to be reimplemented each time. However, the remaining 8000 lines of C code remained largely unchanged from implementation to implementation.

Another useful technique for increasing the portability of system software is to use levels of abstraction (Section 7.4.1). Consider, for example, graphical display routines for a workstation. A user inserts a command such as drawLine into his or her source code. The source code is compiled and then linked with graphical display routines. At run time, drawLine causes the workstation to draw a line on the screen as specified by the user. This can be implemented using two levels of abstraction. The upper level, implemented in a high-level language, interprets the user's command and calls the appropriate lower-level code artifact to execute that command. If the graphical display routines are ported to a new type of workstation, then no changes need be made to the user's code or the upper level of the graphical display routines. However, the lower-level code artifacts of the routines have to be reimplemented, because they interface with the actual hardware, and the hardware of the new workstation is different from that of the workstation on which the package was previously implemented. This technique also has been used successfully for porting communications software that conforms to the seven levels of abstraction of the ISO-OSI model [Tanenbaum, 2002].

## 8.13.2 Portable Application Software

With regard to application software, rather than system software such as operating systems and compilers, it generally is possible to implement the product in a high-level language. Section 15.1 points out that frequently no choice can be made with regard to implementation language, but that when it is possible to select a language, the choice should be made on the basis of cost-benefit analysis (Section 5.2). One factor that must enter into the cost-benefit analysis is the impact on portability.

At every stage in the development of a product, decisions can be made that result in a more portable product. For example, some compilers distinguish between uppercase and lowercase letters. For such a compiler, This_Is_A_Name and this_is_a_name are different variables. But other compilers treat the two names the same. A product that relies on differences between uppercase letters and lowercase letters can lead to hard-to-detect faults when the product is ported.

Just as frequently no choice can be made of programming language; also no choice may be allowed in the operating system. However, if at all possible, the operating system under which the product runs should be a popular one. This is an argument in favor of the UNIX operating system. UNIX has been implemented on a wide range of hardware. In addition, UNIX, or more precisely, UNIX-like operating systems, have been implemented on top of mainframe operating systems such as IBM VM/370 and VAX/VMS. For personal computers, it remains to be seen whether Linux will overtake Windows as the most widely used operating system. Just as use of a widely implemented programming language promotes portability, so too does use of a widely implemented operating system.

To facilitate the moving of software from one UNIX-based system to another, the Portable Operating System Interface for Computer Environments (POSIX) was developed [NIST 151, 1988]. POSIX standardizes the interface between an application program and a UNIX operating system and has been implemented on a number of non-UNIX operating systems as well, broadening the number of computers to which application software can be ported with little or no problem.

Language standards can play their part in achieving portability. If the coding standards of a development organization stipulate that only standard constructs may be used, then the resulting product is more likely to be portable. To this end, programmers must be provided a list of nonstandard features supported by the compiler but whose use is forbidden without prior managerial approval. Like other sensible coding standards, this one can be checked by machine.

Graphical user interfaces similarly are becoming portable via the introduction of standard GUI languages. Examples of these include Motif and X11. The standardization of GUI languages is in reaction to the growing importance of GUIs, and the resulting need for portability of human-computer interfaces.

It is also necessary to plan for potential lack of compatibility between the operating system under which the product is being constructed and any future operating systems to which the product may be ported. If at all possible, operating system calls should be localized to one or two code artifacts. In any event, every operating system call must be carefully documented. The documentation standard for operating system calls should assume that the next programmer to read the code will have no familiarity with the current operating system, often a reasonable assumption.

Documentation in the form of an installation manual should be provided to assist with future porting. That manual points out what parts of the product have to be changed when porting the product and what parts may have to be changed. In both instances, a careful explanation must be provided of what has to be done and how to do it. Finally, lists of changes that have to be made in other manuals, such as the user manual or the operator manual, also must appear in the installation manual.

## 8.13.3 Portable Data

The problem of portability of data can be vexing. Problems of hardware incompatibilities were pointed out in Section 8.11.1, but even after such problems have been solved, software incompatibilities remain. For instance, the format of an indexed-sequential file is determined by the operating system; a different operating system generally implies a different format. Many files require headers containing information such as the format of the data in that file. The format of a header almost always is unique to the specific compiler and operating system under which that file was created. The situation can be even worse when database management systems are used.

The safest way of porting data is to construct an unstructured (sequential) file, which can then be ported with minimal difficulty to the target machine. From this unstructured file, the desired structured file can be reconstructed. Two special conversion routines have to be implemented, one running on the source machine to convert the original structured file into sequential form and one running on the target machine to reconstruct the structured file from the ported sequential file. Although this solution seems simple enough, the two routines are nontrivial when conversions between complex database models have to be performed.

FIGURE 8.14 Strengths of and impediments to reuse and portability, and the section in which the topic is discussed.

| Strengths | Impediments |
| :--- | :--- |
| **Reuse** | |
| Shorter development time (Section 8.1) | NIH syndrome (Section 8.2) |
| Lower development cost (Section 8.1) | Potential quality issues (Section 8.2) |
| Higher-quality software (Section 8.1) | Retrieval issues (Section 8.2) |
| Shorter maintenance time (Section 8.10) | Cost of making a component reusable (opportunistic reuse) (Section 8.2) |
| Lower maintenance cost (Section 8.10) | Cost of making a component for future (systematic reuse) (Section 8.2) |
| | Legal issues (contract software only) (Section 8.2) |
| | Lack of source code for COTS components (Section 8.2) |
| **Portability** | |
| Software has to be ported to new hardware every 4 years or so (Section 8.12) | Potential incompatibilities: |
| Most copies COTS software can be sold (Section 8.12) | Hardware (Section 8.11.1) |
| | Operating systems (Section 8.11.2) |
| | Numerical software (Section 8.11.3) |
| | Compilers (Section 8.11.4) |
| | Data formats (Section 8.13.3) |

## 8.13.4 Model-Driven Architecture

The model-driven architecture (MDA) is an emerging technology that achieves portability by entirely decoupling the functionality of a software product from its implementation. MDA is outlined in Section 18.2.

We conclude this chapter with a summary of the strengths and impediments to reuse and portability (Figure 8.14); the section in which each item is discussed.

## Chapter Review

Reuse is described in Section 8.1. Various impediments to reuse are described in Section 8.2. Two reuse case studies are presented in Section 8.3. The impact of the object-oriented paradigm on reuse is analyzed in Section 8.4. Reuse during design and implementation is the subject of Section 8.5; the topics covered include frameworks, patterns, software architecture, and component-based software engineering. Design patterns are then described in greater detail in Section 8.6. In Section 8.7, categories of designs are presented. The strengths and weaknesses of design patterns are analyzed in Section 8.8. The impact of the World Wide Web on reuse is discussed in Section 8.9, and the impact of reuse on postdelivery maintenance in Section 8.10. Portability is discussed in Section 8.11. Portability can be hampered by incompatibilities caused by hardware (Section 8.11.1), operating systems (Section 8.11.2), numerical software (Section 8.11.3), or compilers (Section 8.11.4). Nevertheless, it is extremely important to try to make all products as portable as possible (Section 8.12). Ways of facilitating portability include using popular high-level languages, isolating the nonportable pieces of a product (Section 8.13.1), adhering to language standards (Section 8.13.2), portable data (Section 8.13.3), and model-driven architecture (Section 8.13.4).
