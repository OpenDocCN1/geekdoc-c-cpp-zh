One specific note I need to make at this point is that µC/OS-II employs a diametrically different porting and configuring policy than QF. Whereas QF is deployed as a fine-granularity library that allows the linker to eliminate any unused object modules at link time, µC/OS-II is configured mostly at compile time via configuration macros located in the os_cfg.h header file [Labrosse 02]. Most of the µC/OS-II code is compiled into just one monolithic object module (ucos_ii.o), which the linker cannot chop into pieces easily.4 The point to remember is that you need to recompile the QF library whenever you change the µC/OS-II configuration (the os_cfg.h file), because QF relies on some of this configuration.

# 8.3.1 The qep_port.h Header File

The platform-specific qep_port.h header file, shown in Listing 8.14, reuses the µC/OS-II configuration defined in the os_cpu.h header file. You typically don't need to modify qep_port.h to work with any other µC/OS-II port.

```
Listing 8.14 The qep_port.h header file for µC/OS-II

#ifndef qep_port_h
#define qep_port_h

(1) #include "ucos_ii.h"       /* uC/OS-II include file */

/* Exact-width integer types, as defined in uC/OS-II */
(2) typedef INT8S   int8_t;
    typedef INT16S  int16_t;
    typedef INT32S  int32_t;
    typedef INT8U   uint8_t;
    typedef INT16U  uint16_t;
    typedef INT32U  uint32_t;

(3) #include "qep.h"            /* QEP platform-independent public interface */

#endif                         /* qep_port_h */
```

4 Some linkers can still remove unused code, even from a single object module, but most linkers simply pull in the entire object module.