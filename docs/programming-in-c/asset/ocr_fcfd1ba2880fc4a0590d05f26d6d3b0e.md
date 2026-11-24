# C11 KEYWORDS

The list of reserved keywords in C11 is given below. Since they are used by the language, these keywords are not available for re-definition in the program.

| auto | float | signed | _Alignas (since C11) |
| break | for | sizeof | _Alignof (since C11) |
| case | goto | static | _Atomic (since C11) |
| char | if | struct | _Bool (since C99) |
| const | inline (since C99) | switch | _Complex (since C99) |
| continue | int | typedef | _Generic (since C11) |
| default | long | union | _Imaginary (since C99) |
| do | register | unsigned | _Noreturn (since C11) |
| double | restrict (since C99) | void | _Static_assert (since C11) |
| else | return | volatile | _Thread_local (since C11) |
| enum | short | while | |
| extern | | | |

# THEME OF C11 REVISIONS

The security of “C” language has always been a matter of concern. Insecure features – such as string manipulation functions that don’t check bounds and file I/O functions that don’t validate their arguments – have been a source of malicious code attacks. C11 tackles these issues with a new set of safer standard functions that aim to replace the traditional unsafe functions (although the latter are still available in C11). Additionally, C11 includes Unicode support, compliance with IEC 60559 floating-point arithmetic and IEC 60559 complex arithmetic, memory alignment facilities, anonymous structures and unions, the _Noreturn function specifier, and most importantly – multithreading support. Let’s look at some of these features more closely.

# MULTITHREADING

For the typical C programmer, the biggest change in C11 is its standardized multithreading support. C of course had supported multithreading for decades. However, all of the popular C threading libraries have thus far been non-standard extensions, and hence non-portable. The new C11 header file <threads.h> declares functions for creating and managing threads, mutexes, condition variables, and the _Atomic type qualifier. Another new header file, <stdatomic.h>, declares facilities for uninterruptible objects access. Finally, C11 introduces a new storage class specifier, _Thread_local (the C equivalent of C++11’s thread_local). A variable declared _Thread_local isn’t shared by multiple threads. Rather, every thread gets a unique copy thereof.