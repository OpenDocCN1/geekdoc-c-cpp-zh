
bad news is that all SRAM areas in that EVB have been predefined and only recommended stuff should be stored or located at those related areas.

In Tiva™ C Series LaunchPad EVB, the memory map and the programming of the MPU split the memory map into different regions. Each region has a defined memory type, and some regions have additional memory attributes. The memory type and attributes determine the behavior of accesses to the region.

The memory types can be defined as:

- Normal: The processor can reorder transactions for efficiency and perform speculative reads.
- Device: The processor preserves transaction order relative to other transactions to Device or Strongly Ordered memory.
- Strongly Ordered: The processor preserves transaction order relative to all other transactions.

The different ordering requirements for Device and Strongly Ordered memory mean that a memory system can buffer a write to Device memory but must not buffer a write to Strongly Ordered memory. An additional memory attribute is Execute Never (XN), which means the processor prevents instruction accesses. A fault exception is generated only on execution of an instruction executed from an XN region.

Table 3.3 shows the behavior of accesses to each region in the memory map. Tiva™ C Series devices may have reserved memory areas within the address ranges.

| Address Range | Memory Region | Memory Type | Execute Never (XN) | Description |
|---|---|---|---|---|
| 0x0000.0000–0x1FFF.FFFF | Code/Interrupt Table | Normal | – | This executable region is for program code. Data can also be stored here. |
| 0x2000.0000–0x3FFF.FFFF | SRAM | Normal | – | This executable region is for data. Code can also be stored here. This region includes bit band and bit band alias areas. |
| 0x4000.0000–0x5FFF.FFFF | Peripheral | Device | XN | This region includes bit band and bit band alias areas. |
| 0x6000.0000–0x9FFF.FFFF | External RAM | Normal | – | This executable region is for data. |
| 0xA000.0000–0xDFFF.FFFF | External Device | Device | XN | This region is for external device memory. |
| 0xE000.0000–0xE00F.FFFF | Private Peripheral Bus | Strongly Ordered | XN | This region includes the NVIC, system timer, and system control block. |
| 0xE010.0000–0xFFFF.FFFF | Reserved | – | – | – |

![](img/29c1e26d256d271a32813b5132218e81_175_0.png)

Figure 3.51. The optimization wizard for our sample project. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

The Code, SRAM, and external RAM regions can hold programs. However, it is recommended that programs always use the Code region because the Cortex-M4F has separate buses that can perform instruction fetches and data accesses simultaneously. The MPU can override the default memory access behavior described in this section. The Cortex-M4F prefetches instructions ahead of execution and speculatively prefetches from branch target addresses.

## 3.6.8 ARM® Optimizations

In the Keil® µVision5 IDE, exactly in the ARM® Compiler, armcc can be used to optimize your codes for small code size and high performance.

The compiler provides two options for optimizing for code size and performance:

- Ospace: Causes the compiler to optimize mainly for code size. This is the default option.
- Otime: Causes the compiler to optimize mainly for speed.

An example of using the Optimization function for our sample project MyProject is shown in Figure 3.51. To open this wizard, go to Project|Options for Target Project and select the C/C++ tab.

The actual optimizations performed by the compiler depend both on the level of the optimization chosen by the users, and whether the user is optimizing for the program performance or the program’s code size.

The MDK µVision5 compiler supports the following optimization levels:

- O0: Minimum optimization. This level turns off most optimizations. When debugging is enabled, this option gives the best possible debug view because the structure of the generated code directly corresponds to the source code.
- O1: Restricted optimization. The compiler only performs optimizations that can be described by debug information. Removes unused inline functions and unused static functions. The compiler also turns off optimizations that seriously degrade the debug view. If used with -debug in the command line, this option gives a generally satisfactory debug view with good code density.
- O2: High optimization. If used with -debug, the debug view might be less satisfactory because the mapping of object codes to source codes is not always clear. The compiler may perform optimizations that cannot be described by debug information and inline functions automatically.
- O3: Maximum optimization. When debugging is enabled, this option typically gives a poor debug view. ARM® recommends debugging at lower optimization levels.

It can be found from Figure 3.51 that the compiler is selected to perform an O1 level optimization with the Optimize for Time checkbox selected for our sample project MyProject. This means that our project will have a restricted optimization with speed as the optimization target.

If you use O3 and Optimize for Time together, the compiler performs extra optimizations that are more aggressive, such as:

- High-level scalar optimizations, including loop unrolling. This can give significant performance benefits at a small code size cost, but at the risk of a longer build time.

A point to be noted is: Do not rely on the implementation details of these optimizations, because they might change in future releases.

By default, the compiler optimizes to reduce image size at the expense of a possible increase in execution time. That is, Ospace is the default, rather than Otime. Note that Ospace is not affected by the optimization level Onum. That is, O3 Ospace enables more optimizations than O2 Ospace, but does not perform more aggressive size reduction.

Another optimization function can be found from the Target tab under the Options for Target Project menu item. An example of using this optimization for our sample project MyProject is shown in Figure 3.52.

In the Code Generation group, the user can select the code optimization mode, either the Cross-Module Optimization or the Micro LIB.

- The Cross-Module Optimization can help users to reduce the code size by placing unused functions into separate sections in the ELF file, and therefore these sections can be omitted if they are not referenced during the linking stage.
- The Micro LIB can be used to optimize devices with small memory foot-prints. If this option is not selected, the standard C library, which is optimized mostly for performance, is selected. The Micro LIB run-time library is much smaller in program size compared with that of the C standard library, but it is slower with some limitations in the optimization functions.

The Floating Point Hardware selection enables users to use different library for this code optimization. You can select to use either the Floating Point Unit, a standard C library or the Micro LIB as the optimization library.

## 3.7 THE TIVAWARE™ FOR C SERIES SOFTWARE SUITE

![](img/29c1e26d256d271a32813b5132218e81_177_0.png)

Figure 3.52. An example of using the code optimization under the Target tab. (Reproduced with permission from ARM® Limited. Copyright © ARM Limited.)

All TivaWare™ for C Series software has a free license and allows royalty-free use so users can create and build full-function, easy-to-maintain code. TivaWare™ for C Series software is written entirely in C to make development and deployment efficient and easy. The complete TivaWare™ for C Series software suite includes:

- Royalty-free libraries (Peripheral, USB, Graphics, Sensor)
- Powerful utilities
- Kit- and peripheral-specific code examples for different devices
- Release notes and related documentation
- Speeds design and development
- Written entirely in C
- Everything you need to use your Tiva™ C Series kits or boards

The Tiva™ C Series software supports different development tools and IDEs, and the following development tools and IDEs are included:

- TivaWare™ C Series for Code Composer Studio™ (CCS)
- TivaWare™ C Series for IAR Embedded Workbench
- TivaWare™ C Series for Keil® ARM®-MDK µVision®
- TivaWare™ C Series for Mentor Sourcery CodeBench

All of these IDEs and development suites support Tiva™ C Series software with a limitation (32 KB) on SRAM in the related EVB. The Stellaris® ICDI provides a built-in debug interface with a debugger to work with these IDEs via the JTAG/OCDS interface protocol.
