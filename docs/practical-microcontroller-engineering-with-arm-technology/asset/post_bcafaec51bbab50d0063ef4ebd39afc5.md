
## Table 4.23. The most often used special registers in the Cortex-M4 processor.

| Register | Named Register String Name in __asm() |
| :--- | :--- |
| APSR | "apsr" |
| BASEPRI | "basepri" |
| BASEPRI_MAX | "basepri_max" |
| CONTROL | "control" |
| EAPSR (EPSR + APSR) | "epsr" |
| EPSR | "epsr" |
| FAULTMASK | "faultmask" |
| IAPSR (IPSR + APSR) | "iapsr" |
| IEPSR (IPSR + EPSR) | "iepsr" |
| IPSR | "ipsr" |
| MSP | "msp" |
| PRIMASK | "primask" |
| PSP | "psp" |
| PSR | "psr" |
| R0 - R12 | "r0" - "r12" |
| R13 | "r13" or "sp" |
| R14 | "r14" or "lr" |
| R15 | "r15" or "pc" |
| XPSR | "xpsr" |

However, for these limitations the inline assembler is still a powerful tool to facilitate programmers to build their mix-code applications easily and quickly. The inline assembler provides great flexibility for users to access the low-level components from their high-level code program. In addition to the inline assembler, the Keil® ARM® C/C++ Compiler also supports a feature called embedded assembler, and that feature enables user to create some assembly functions in a C/C++ program.

Figure 4.21 shows some examples of using the inline assembler to call assembly instructions to perform special functions from the C program.

Similar to inline assembly, the opposite way is also working. This means that you can call a C function from assembly codes. You can use IMPORT instruction to select and import your C function into the assembly codes and use BL to call this C function.

Figure 4.22 shows an example of using these instructions to call a C function from assembly codes to perform some addition function, and return result to the assembly codes.

## 4.5.5 Idiom Recognition

The so-called idiom recognition means that when some C codes are constructed in a special way, the C/C++ Compiler can automatically recognize and convert those codes into a special instruction sequence that can be executed by the microcontroller system. The Keil®

```c
/* call inline assembler to perform addition with s1 and s2, returned result is in res */
int ADD32(int s1, int s2)
{
    int res;
    __asm
    {
        ADD res, s1, s2
    }
    return res;
}

/* call inline assembler to enable the CPU to enter the sleep mode */
void CPUSleep(void)
{
    __asm (" WFI\n");
    return;
}
```

Figure 4.21. Some examples of using inline assembler from C codes.

ARM® C/C++ Compiler supports a limited number of idiom recognition forms, as shown in Table 4.24.

## 4.5.6 C Programming Development Guideline and Procedure

Now we have a clear picture about the ARM® Cortex®-M4 Microcontroller assembly instruction set and related intrinsic functions provided by the Keil® ARM® C/C++ Compiler and CMSIS Core. It looks like we are ready to use C codes to develop and build our applications to access Cortex-M4 MCU and peripherals to fulfill our desired tasks. However, before we can do that, we need to get some detailed knowledge about C program development guidelines and procedures, as well as special definitions used by the C codes for the Cortex-M4 processor and actual registers and peripherals.

```c
/* call C function from assembly codes to perform an addition with s1 and s2, returned result is in res */
/* definition of the C function ADD_C */
int ADD_C(int s1, int s2)
{
    int res;
    res = s1 + s2;
    return res;
}
; C call function ADD_C to perform addition and get result from R0 = res
MOVS    R0, #0x3    ; assembly codes, R0 = 0x3
MOVS    R1, #0x2    ; assembly codes, R1 = 0x2
IMPORT  ADD_C       ; import C function ADD_C
BL      ADD_C       ; call C function ADD_C to do the addition
```

Figure 4.22. An example of calling a C function from the assembly codes.

## Table 4.24. Some idiom recognition forms in Keil® ARM® C/C++ Compiler.

| Instruction | C code can be recognized by C/C++ Compiler |
| :--- | :--- |
| BFC | x.b = 0; |
| BFI | x.b = n; |
| MLA | x+=y*z; |
| MLS | c -= a * b; |
| PKHBT | (a & 0xFFFF0000) \| (b & 0x0000FFFF); |
| PKHTB | (a & 0xFFFF0000) \| ((b >> 1) & 0x0000FFFF); |
| SMLABB | x16*y16 + x32; |
| SMLABT | x * (y >> 16) + z32; |
| SMLALB | ((int)((long long)1 * x) >> 32); |
| SMLALL | x16 * y16; |
| SMLULB | (x16 * y16) * x16; |
| SMLULT | x16 * (x16 >> 16); |
| SMLUTB | (x16 >> 16) * (y16 >> 16); |
| SMLUTT | ((long long) x * y) >> 16; |
| SMLUWB | (((long long) x * x * y) >> 16) >> 16; |
| SMLWT | (x * ~8) ? -8 : (x * 7 ? 7 : x); |
| SSAT | ((a < 24) >> 24) + i; |
| SXTAB | ((a <= 16) >> 16) + i; |
| SXTAH | u64 a; a += ((u64) x * x); |
| UMLAL | ((unsigned)((a << 24) >> 24) = i; |
| UXTAB | ((a << 16) >> 16) + i; |

First let's have a closer look at the organization of a C programming project.

## 4.5.1 Organization of the C Program Files

A complete C/C++ project contains multiple files and it is composed of the following files:

- The header files
- The implementation files
- The application files

The purpose of the header files is to define all variables, constants, and functions used in this project. In other words, the header files provide the abstract definitions for all variables, constants, and functions without concrete descriptions.

For example, the variables and constants can be defined by their names or data types, with or without actual initial values. The functions may be defined by their names, returning data types (void if no returning data), and passed arguments (including the arguments' nominal names and data types) without a detailed function body.

The implementation files contain the detailed definitions and descriptions about all functions, including the function body, which are defined in the header files. In some simple applications, the implementation files can be combined with the application files to be discussed below.

The application files are the main program bodies, and they contain everything the developers need to build and run their project successfully. The user's codes should be included in this application file. The application files are needed to be compiled and linked with the system and other external files together to get the final executable file. In most systems, the linker is included inside the compiler.

### 4.5.6.2 The Header Files

There are two kinds of header files, the system header files and user header files. The system header files are generated by the vendors and the software manufacturers, and these header files generally come with the system software together.

Users need to include these system header files in their user header files or application files to access those system variables and functions by using the system including style, such as `#include <stdio.h>`, where the `stdio.h` is a system header file and a pair of arrow brackets is needed to enclose it to indicate that this is a system header file.

The user header files are generated by the users based on their actual applications. To include a user header file, you need to use the user including style, such as `#include "myheader.h"`, where the `myheader.h` is a user generated header file and a pair of double quotation marks must be used to enclose it to indicate that this is a user header file.

In recent years, some new software protocols are developed. If you are using some namespaces, you can omit the `.h` extension for the system header file. For example, if you used using namespace `std`; in your header or application files, you can use `#include <stdio>` to include the `stdio.h` system header file.

The following components are regularly included in a header file:

- The `#include` statements used to include all other necessary system or user header files. These should be located at the top of a header file.

- The `#define` statements used to announce and define all variables, constants and functions to be used in the project.

- The `struct` union or `enum` statements used to define some data types as structures or enums to be used in the project. Recall that we defined the `APSR_TYPE` as a structure to save space and integrate all data bits in the `APSR` register into a `struct` body. The structure union enables users to make their projects more portable and object oriented.

- The global variables and constants to be used in the project. All global and constants should be declared in the header files.

- The protocols of all functions to be used in the project. The protocol of a function includes the function name, returning data type, the nominal names of the arguments and data types. The protocol of a function should not contain any details, including the function body, in the header file.

When using the `#define` statement to define variables or functions, one key point to be noted is how to avoid multiple and repeated definitions for the same variable, function, or other header files. One useful way to avoid this is to use the `#ifndef` with `#endif` statement to cover the variables or functions you do not want to define for
