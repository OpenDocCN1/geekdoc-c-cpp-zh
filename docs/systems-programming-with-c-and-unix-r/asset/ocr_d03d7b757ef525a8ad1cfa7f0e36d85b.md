device number. It tells the operating system which set of device driver functions to use to access the device. When the device driver is introduced to the system (either during kernel compilation, or as a dynamically loaded module similar to the concept of “plug and play”), it must register a major device number. It is through this mechanism that a program can use a device filename to access the appropriate functions for interacting with the device.

The second number in each number pair is the minor device number. It is used to provide a unique ID for multiple device filenames that use the same device driver functions. For example, a system may have more than one hard drive of the same type connected to it. In order to allow access to both hard drives, each drive would use a different device filename with the same major device number but with a different minor device number.

Device drivers can seem complicated until a programmer attains some familiarity with them. The intent of this chapter was to provide a general understanding of how I/O works, including I/O with devices. In this context, the most important thing to remember is that devices are accessed just like files, and that device drivers are nothing more than a set of functions customized to each device. For further discussion, the interested reader is directed to the excellent book Linux Device Drivers, 3rd ed., J. Corbet, A. Rubini, and G. Kroah-Hartman, O’Reilly, 2005.

# Questions and Exercises

+   1. Write out the file contents for out.txt as produced by the following code. Give specific byte values. How many total bytes will the file contain at the end of execution?

```
#include <stdio.h>
main()
{
 FILE *fpt;
 int x;

 fpt=fopen("out.txt", "w");
 for (x=0; x<15; x+=2)
 fprintf(fpt, "%2d ",x);
 fclose(fpt);
}
```