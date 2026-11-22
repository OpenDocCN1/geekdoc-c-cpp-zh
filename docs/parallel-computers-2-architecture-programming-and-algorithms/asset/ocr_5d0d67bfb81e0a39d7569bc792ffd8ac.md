String instructions perform operations on strings of data in the form of 8-bit bytes. These represent characters from a possible set of 256, including for example the ascii and ebcdic standards. In contrast with the CYBER 203, the CYBER 205 implements only one such byte-oriented instruction:

```
MOVL [A,X],[C,Y].18 The bytes in A are moved left to become the bytes of C. Repeats of byte 18 are brought in from the right as required.
```

The logical string operations, on the other hand, perform logical operations on strings of single bits. Eight logical operations are provided in separate instructions, for example:

```
AND [A,X],[B,Y],[C.Z] The logical bit-by-bit AND of the bits in A with the bits in B form the bits of C.
```

```
NOR [A,X],[B,Y],[C.Z] The NOT of the inclusive OR of the bits of A with the bits of B form the bits of C.
```

The monitor instructions function only when the machine is in monitor mode. They are used by the operating system to load and store associative words to absolute addresses in memory in order to manage the virtual memory system and to deal with interrupts. These instructions cannot be executed in a user program without causing a program fault.

# 2.3.5 Software

The software used on the CYBER 205 is a development of that written for the CDC STAR 100, and has been in operational use on the STAR 100, CYBER 203 or CYBER 205 since 1974. The principal items of software are:

+   (1) CYBER 205-OS—a batch and interactive operating system;
+   (2) CYBER 200 FORTRAN—a vectorising compiler for the main high-level language;
+   (3) CYBER 200 META—the assembler language that gives access to all the hardware features of the machine;
+   (4) CYBER utilities—including a loader and file editing and maintenance facilities.

The CYBER 200 operating system is designed to handle batch and interactive access, either locally or from remote sites, via a front-end computer such as a CYBER 180 series, IBM or VAX. The mass storage for user files is on CDC 819 disc units (capacity 4800 Mbit, average data rate