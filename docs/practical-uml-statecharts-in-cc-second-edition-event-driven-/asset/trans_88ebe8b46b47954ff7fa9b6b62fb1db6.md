

analogy is remarkably accurate, it hasn't particularly caught on with readers, even though providing such a metaphor is one of the key practices of eXtreme Programming (XP) and other agile methods.

Respecting readers' feedback, I decided to remove the quantum metaphor from this edition. For historical reasons, the word quantum still appears in the names of the software components, and the prefix Q is consistently used in the code for type and function names to clearly distinguish the QP code from other code, but you don't need to read anything into these names.

## What You Need to Use QP

Most of the code supplied with this book is highly portable C or C++, independent of any particular CPU, operating system, or compiler. However, to focus the discussion I provide executable examples that run in a DOS console under any variant of Windows. I've chosen the legacy 16-bit DOS as a demonstration platform because it allows programming a standard x86-based PC at the bare-metal level. Without leaving your desktop, you can work with interrupts, directly manipulate CPU registers, and directly access the I/O space. No other modern 32-bit development environment for the standard PC allows this much so easily.

The additional advantage of the legacy DOS platform is the availability of mature and free tools. To that end, I have compiled the examples with the legacy Borland Turbo C++ 1.01 toolset, which is available for a free download from Borland.

To demonstrate modern embedded systems programming with QP, I also provide examples for the inexpensive ARM Cortex-M3-based Stellaris EV-LM3S811 evaluation kit from Luminary Micro. The Cortex-M3 examples use the exact same source code as the DOS counterparts and differ only in the board support package (BSP). The Cortex-M3 examples require the 32KB-limited KickStart edition of the IAR EWARM toolset, which is included in the Stellaris kit and is also available for a free download from IAR.

Finally, some examples in this book run on Linux as well as any other POSIX-compliant operating system such as BSD, QNX, Mac OS X, or Solaris. You can also build the Linux examples on Windows under Cygwin.

2 At the time of this writing, the EK-LM3S811 kit was available for $49 (www.luminarymicro.com).

The companion Website to this book at www.quantum-leaps.com/psicc2 provides the links for downloading all the tools used in the book, as well as other resources. The Website also contains links to dozens of QP ports to various CPUs, operating systems, and compilers. Keep checking this Website; new ports are added frequently.

## Intended Audience

This book is intended for the following software developers interested in event-driven programming and modern state machines:

- Embedded programmers and consultants will find a complete, ready-to-use, event-driven infrastructure to develop applications. The book describes both state machine coding strategies and, equally important, a compatible real-time framework for executing concurrent state machines. These two elements are synergistically complementary, and one cannot reach its full potential without the other.
- Embedded developers looking for a real-time kernel or RTOS will find that the QP event-driven platform can do everything one might expect from an RTOS and that, in fact, QP actually contains a fully preemptive real-time kernel as well as a simple cooperative scheduler.
- Designers of ultra low-power systems, such as wireless sensor networks, will find how to scale down the event-driven, state machine-based approach to fit the tiniest MCUs. The ultra-light QP-nano version (Chapter 12) combines a hierarchical event processor, a real-time framework, and either a cooperative or a fully preemptive kernel in just 1–2KB of ROM.
- On the opposite end of the complexity spectrum, designers of very large-scale, massively parallel server applications will find that the event-driven approach combined with hierarchical state machines scales up easily and is ideal for managing very large numbers of stateful components, such as client sessions. As it turns out, the “embedded” design philosophy of QP provides the critical per-component efficiency both in time and space.
- The open-source community will find that QP complements other open-source software, such as Linux or BSD. The QP port to Linux (and more generally to POSIX-compliant operating systems) is described in Chapter 8.
- GUI developers and computer game programmers using C or C++ will find that QP very nicely complements GUIs libraries. QP provides the high-level “screen logic” based on hierarchical state machines, whereas the GUI libraries handle low-level widgets and rendering of the images on the screen.
- System architects might find in QP a lightweight alternative to heavyweight design automation tools.
- Users of design automation tools will gain deeper understanding of the inner workings of their tools. The glimpse “under the hood” will help them use the tools more efficiently and with greater confidence.

Due to the code-centric approach, this book will primarily appeal to software developers tasked with creating actual, working code, as opposed to just modeling. Many books about UML already do a good job of describing model-driven analysis and design as well as related issues, such as software development processes and modeling tools.

This book does not provide yet another CASE tool. Instead, this book is about practical, manual coding techniques for hierarchical state machines and about combining state machines into robust event-driven systems by means of a real-time framework.

To benefit from the book, you should be reasonably proficient in C or C++ and have a general understanding of computer architectures. I am not assuming that you have prior knowledge of UML state machines, and I introduce the underlying concepts in a crash course in Chapter 2. I also introduce the basic real-time concepts of multitasking, mutual exclusion, and blocking in Chapter 6.

## The Companion Websites

This book has a companion Website at www.quantum-leaps.com/psicc2 that contains the following information:

- Source code downloads for QP/C, QP/C++, and QP-nano
- All QP ports and examples described in the book
- Reference manuals for QP/C, QP/C++, and QP-nano in HTML and CHM file formats
- Links for downloading compilers and other tools used in the book
- Selected reviews and reader feedback
- Errata

Additionally, the Quantum Leaps Website at www.quantum-leaps.com has been supporting the QP user community since the publication of the first edition of PSICC in 2002. This Website offers the following resources:

- Latest QP downloads
- QP ports and development kits
- Programmer manuals
- Application notes
- Resources and goodies such as Visio stencils for drawing UML diagrams, design patterns, links to related books and articles, and more
- Commercial licensing and technical support information
- Consulting and training in the technology
- News and events
- Discussion forum
- Newsletter
- Blog
- Links to related Websites
- And more

Finally, QP is also present on SourceForge.net—the world's largest repository of open source code and applications. The QP project is located at https://sourceforge.net/projects/qpc/.

## Acknowledgments

First and foremost, I'd like to thank my wonderful family for the unfading support over the years of creating the software and the two editions of this book.

I would also like to thank the team at Elsevier, which includes Rachel Roumeliotis and Heather Scherer, and John (Jay) Donahue.

Finally, I'm grateful to all the software developers who contacted me with thought-provoking questions, bug reports, and countless suggestions for improvements in the code and documentation. As a rule, a software system only gets better if it is used and scrutinized by many people in many different real-life projects.

