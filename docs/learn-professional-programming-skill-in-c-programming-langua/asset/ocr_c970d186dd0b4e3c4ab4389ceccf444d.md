# DOS.H

This header file contains various functions for different purposes and operations such as Interrupts handling functions, the Date and Time handling functions, the Disk Management functions, the Terminates and Stay Resident (TSR) functions that are used to develop TSR applications, and the Sound producing functions. Following is the details of these functions:

| Function | Description |
| :--- | :--- |
| absread | This function will be covered in Chapter # 12. |
| abswrite | This function will be covered in Chapter # 12. |
| getdfree | This function will be covered in Chapter # 12. |
| _dos_getdiskfree | This function will be covered in Chapter # 12. |
| getfat | This function will be covered in Chapter # 12. |
| getfatd | This function will be covered in Chapter # 12. |
| disable | It is a macro which is used to disable the hardware interrupt. |
| allocmem | This function will be covered in Chapter # 10. |
| freemem | This function will be covered in Chapter # 10. |
| delay | This function is used to slowdown the execution time of a program or suspends the execution of a program up to a specified time interval. When we run a program then usually the program is executed very fast and we cannot see the step by step execution process of a program or a block of codes. If we want to see the step by step execution of a program or a block of codes then we use the delay() function to slowdown the execution process of a program or a block of codes. For example, in a program if we use a loop that prints ten integer numbers from 1 to 10 and when we run that program then it prints ten integer numbers very fast and we cannot see the execution process of the loop. If we want to see the step by step execution process of the loop then we use the delay() function |