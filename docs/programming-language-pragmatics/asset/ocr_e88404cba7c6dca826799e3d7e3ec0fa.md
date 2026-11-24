# Introduction

The first electronic computers were monstrous contraptions, filling several rooms, consuming as much electricity as a good-size factory, and costing millions of 1940s dollars (but with much less computing power than even the simplest modern cell phone). The programmers who used these machines believed that the computer’s time was more valuable than theirs. They programmed in machine language. Machine language is the sequence of bits that directly controls a processor, causing it to add, compare, move data from one place to another, and so forth at appropriate times. Specifying machine at this level of detail is an enormously tedious task. The following program calculates the greatest common divisor (GCD) of two integers, using Euclid’s algorithm. It is written in machine language, expressed here as hexadecimal (base 16) numbers, for the x86 instruction set.

EXAMPLE 1.1
GCD program in x86
machine language

```
55 89 e5 53 83 ec 04 83 e4 f0 e0 31 00 00 00 89 c3 e8 2a 00
00 00 39 c3 74 10 8b 6d 00 00 00 5d c3 75 f6 89 1c 24 e8 86
75 f6 89 1c 24 e8 86 6e 00 00 00 8b 5d fc 89 c9 29 d9 8b eb eb 90
```

As people began to write larger programs, it quickly became apparent that a less error-prone notation was required. Assembly languages were invented to allow operations to be expressed with mnemonic abbreviations. Our GCD program looks like this in x86 assembly language:

EXAMPLE 1.2
GCD program in x86
assembler

```
pushl %ebp
movl %esp, %ebp
pushl %ebx
subl $4, %esp
andl $-16, %esp
call getint
movl %eax, %ebx
call getint
cmpl %eax, %ebx
je C
A: cmpl %eax, %ebx
	jle D
	subl %eax, %ebx
	jmp A
B: cmpl %eax, %ebx
	jne A
C: movl %ebx, (%esp)
	call putint
	movl $-4(%ebp), %ebx
	leave
	ret
D: subl %ebx, %eax
	jmp B
```