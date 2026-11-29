# µC/OS-III Port for the RX600

This appendix describes the adaptation of µC/OS-III to the Renesas RX600 architecture (this is called a Port). This port was done by Micrium/Renesas and these files will most likely not need to be changed. The Renesas RX600 port works on all RX600 MCUs.

The port files are found in the following directory:

```
\Micrium\Software\uCOS-III\Ports\Renesas\RX600\HEW
\Micrium\Software\uCOS-III\Ports\Renesas\RX600\GNU\RX
```

The µC/OS-III port files for the RX600 consists of four files:

+   OS_CPU.H
+   OS_CPU_C.C
+   OS_CPU_A.INC
+   OS_CPU_A.SRC

The contents of the above port files are explained in detail in the following sections. An explanation about Kernel Aware vs. Non Kernel Aware interrupt handlers is done in section A-7 on page 855. The last section describes how to write ISRs to satisfy µC/OS-III's requirements.

The RX600 programmer's model was presented in Chapter 2, “The Renesas RX600 MCU” on page 675, and it is assumed the reader is familiar with it in this appendix.