# 8.1.4 The qep_port.h Header File

The header file qep_port.h adapts and configures the QEP event processor component of QP. I already discussed this header file in Section 4.8 of Chapter 4. However, qep_port.h also provides macros and typedef's that affect all the other QP components. Therefore, for the completeness of the PAL description, I decided to include here again the explanation of this important header file.

```
Listing 8.2 The qep_port.h header file

#ifndef qep_port_h
#define qep_port_h

(1) #define Q_ROM ???? /* special keyword used for ROM objects */
    /* special pointer variant for accessing const objects in ROM */
(2) #define Q_ROM_VAR ????
    /* platform-specific access to constant data bytes in ROM */
(3) #define Q_ROM_BYTE(rom_var_) ?????

(4) #define Q_SIGNAL_SIZE ? /* size of the QSignal data type */

(5) #include <stdint.h> /* WG14/N843 C99 Standard, Section 7.18.1.1 */
    /* exact-width integer types */
(6) typedef signed char int8_t; /* signed 8-bit integer */
(7) typedef signed int16_t; /* signed 16-bit integer */
(8) typedef signed long int32_t; /* signed 32-bit integer */
(9) typedef unsigned char uint8_t; /* unsigned 8-bit integer */
(10) typedef unsigned short uint16_t; /* unsigned 16-bit integer */
(11) typedef unsigned long uint32_t; /* unsigned 32-bit integer */

(12) #include "qep.h" /* QEP platform-independent public interface */
#endif /* qep_port_h */
```

(1) The Q_ROM macro allows enforcing placement of the constant objects, such as lookup tables, constant strings, and the like, in ROM rather than in the precious RAM. On CPUs with the Harvard architecture (such as 8051 or the Atmel AVR), the code and data spaces are separate and are accessed through different CPU instructions. Various compilers often provide specific extended keywords to designate code or data space, such as the "__code" extended keyword in the