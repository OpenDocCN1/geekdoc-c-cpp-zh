
guage. The definition of C++ is the ISO C++ standard, but that document is neither intended for nor suitable for novices. Don't forget to use your online documentation. If you look at this appendix while working on the early chapters, expect much to be “mysterious,” that is, explained in later chapters.

For standard library facilities, see Appendix B.

The standard for C++ is defined by a committee working under the auspices of the ISO (the international organization for standards) in collaboration with national standards bodies, such as INCITS (United States), BSI (United Kingdom), and AFNOR (France). The current definition is ISO/IEC 14882:2003 Standard for Programming Language C++. It is available electronically and as a book (on paper): The C++ Standard, published by Wiley, ISBN 0470846747.

### A.1.1 Terminology

The C++ standard defines what a C++ program is and what the various constructs mean:

- Conforming: A program that is C++ according to the standard is called conforming (or colloquially, legal or valid).

- Implementation defined: A program can (and usually does) depend on features (such as the size of an int and the numeric value of ‘a’) that are only well defined on a given compiler, operating system, machine architecture, etc. The implementation-defined features are listed in the standard and must be documented in implementation documentation, and many are reflected in standard headers, such as <climits> (see §B.1.1). So, being conforming is not the same as being portable to all C++ implementations.

- Unspecified: The meaning of some constructs is unspecified, undefined, or not conforming but not requiring a diagnostic. Obviously, such features are best avoided. This book avoids them. The unspecified features to avoid include.
  - Inconsistent definitions in separate source files (use header files consistently; see §8.3)
  - Reading and writing the same variable repeatedly in an expression (the main example is a[i]=++i)
  - Many uses of explicit type conversion (casts), especially of reinterpret_cast

### A.1.2 Program start and termination

A C++ program must have a single global function called main(). The program starts by executing main(). The return type of main() is int (void is not a conforming alternative). The value returned by main() is the program’s return value to the system.” Some systems ignore that value, but successful termination is indicated by returning zero and failure by returning a nonzero value or by an uncaught exception (but an uncaught exception is considered poor style).

The arguments to main() can be implementation defined, but every implementation must accept two versions (though only one per program):

```
int main(); // no arguments
int main(int argc, char* argv[]); // argc holds argc C-style strings
```

The definition of main() need not explicitly return a value. If it doesn’t, “dropping through the bottom,” it returns a zero. This is the minimal C++ program:

```
int main() { }
```

If you define a global (namespace) scope object with a constructor and a destructor, the constructor will logically be executed “before main()” and the destructor logically executed “after main()” (technically, executing those constructors is part of invoking main() and executing the destructors part of returning from main()). Whenever you can, avoid global objects, especially global objects requiring non-trivial construction and destruction.

### A.1.3 Comments

What can be said in code, should be. However, C++ offers two comment styles to allow the programmer to say things that are not well expressed as code:

```
// this is a line comment
```

```
/*
 this is a
 block comment
 */
```

Obviously, block comments are mostly used for multi-line comments, though some people prefer single-line comments even for multiple lines:

```
// this is a
// multi-line comment
// expressed using three line comments
```

```
/* and this is a single line of comment expressed using a block comment */
```

Comments are essential for documenting the intent of code; see also §76.4.

## A.2 Literals

Literals represent values of various types. For example, the literal 12 represents the integer value “twelve”; “Morning” represents the character string value Morning; and true represents the Boolean value true.

### A.2.1 Integer literals

Integer literals come in three varieties:

- Decimal: a series of decimal digits
  - Decimal digits: 0, 1, 2, 3, 4, 5, 6, 7, 8, and 9
- Octal: a series of octal digits starting with 0
  - Octal digits: 0, 1, 2, 3, 4, 5, 6, and 7
- Hexadecimal: a series of hexadecimal digits starting with 0x or 0X
  - Hexadecimal digits: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, a, b, c, d, e, f, A, B, C, D, E, and F

A suffix u or U makes an integer literal unsigned (§2.5.3), and a suffix l or L makes it long; for example, 10u and 123456UL.

### A.2.1.1 Number systems

We usually write out numbers in decimal notation. 123 means 1 hundred plus 2 tens plus 3 ones, or 1*100+2*10+3*1, or (using ^ to mean “to the power of”) 1*10^2+2*10^1+3*10^0. Another word for decimal is base-10. There is nothing really special about 10 here. What we have is 1*base^2+2*base^1+3*base^0 where base==10. There are lots of theories about why we use base-10. One theory has been “built into” some natural languages: we have ten fingers and each symbol, such as 0, 1, and 2, that directly stands for a value in a positional number system is called a digit. Digit is Latin for “finger.”

Occasionally, other bases are used. Typically, positive integer values in computer memory are represented in base-2 (it is relatively easy to reliably represent 0 and 1 as physical states in materials), and humans dealing with low-level hardware issues sometimes use base-8 and more often base-16 to refer to the content of memory.

Consider hexadecimal. We need to name the 16 values from 0 to 15. Usually, we use 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F, where A has the decimal value 10, B the decimal value 11, and so on:

```
A==10, B==11, C==12, D==13, E==14, F==15
```

We can now write the decimal value 123 as 7B using the hexadecimal notation. To see that, note that in the hexadecimal system 7B means 7*16+11, which is (decimal) 123. Conversely, hexadecimal 123 means 1*16^2+2*16+3, which is 1*256+2*16+3, which is (decimal) 291. If you have never dealt with non-decimal integer representations, we strongly recommend you try converting a few numbers to and from decimal and hexadecimal. Note that a hexadecimal digit has a very simple correspondence to a binary value:

| Hexadecimal and binary | | | | | | | | |
|---|---|---|---|---|---|---|---|---|
| hex | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| binary | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110 | 0111 |
| hex | 8 | 9 | A | B | C | D | E | F |
| binary | 1000 | 1001 | 1010 | 1011 | 1100 | 1101 | 1110 | 1111 |

This goes a long way toward explaining the popularity of hexadecimal notation. In particular, the value of a byte is simply expressed as two hexadecimal digits.

In C++, (fortunately) numbers are decimal unless we specify otherwise. To say that a number is hexadecimal, we prefix 0X ("X for hex"), so 123==0x7B and 0X123==291. We can equivalently use a lowercase x, so we also have 123==0x7B and 0x123==291. Similarly, we can use lowercase a, b, c, d, e, and f for the hexadecimal digits. For example, 123==0x7b.

Octal is base-8. We need only eight octal digits: 0, 1, 2, 3, 4, 5, 6, 7. In C++, base-8 numbers are represented starting with a 0, so 0123 is not the decimal number 123, but 1*8^2+2*8+3, that is, 1*64+2*8+3, or (decimal) 83. Conversely, octal 83, that is, 083, is 8*8+3, which is (decimal) 67. Using C++ notation, we get 0123==83 and 083==67.

Binary is base-2. We need only two digits, 0 and 1. We cannot directly represent base-2 numbers as literals in C++. Only base-8 (octal), base-10 (decimal), and base-16 (hexadecimal) are directly supported as literals as input and output formats for integers. However, binary numbers are useful to know even if we cannot directly represent them in C++ text. For example, (decimal) 123 is

```
1*2^6+1*2^5+1*2^4+1*2^3+0*2^2+1*2^1+1,
```

which is 1*64+1*32+1*16+1*8+0*4+1*2+1, which is (binary) 1110111.

### A.2.2 Floating-point literals

A floating-point literal contains a decimal point (.), an exponent (e.g., e3), or a floating-point suffix (d or f). For example:

- 123 // int (no decimal point, suffix, or exponent)
- 123. // double: 123.0
