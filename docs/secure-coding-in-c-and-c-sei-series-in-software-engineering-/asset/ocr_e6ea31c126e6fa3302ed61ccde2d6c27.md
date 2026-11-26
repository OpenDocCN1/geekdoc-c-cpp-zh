```
22   00 00 00 00
23
24   /* exploit code */
25   b8 0b    /* mov    $0xb, %eax */
26   8d 1c 24 /* lea    (%esp), %ebx */
27   8d 4c 24 f0 /* lea    -0x10(%esp), %ecx */
28   8d 54 24 ec /* mov    -0x14(%esp), %edx */
29   cd 50    /* int    $0x50 */
```

The lea instruction used in this example stands for “load effective address.” The lea instruction computes the effective address of the second operand (the source operand) and stores it in the first operand (destination operand). The source operand is a memory address (offset part) specified with one of the processor’s addressing modes; the destination operand is a general-purpose register. The exploit code works as follows:

+   1. The first mov instruction is used to assign 0xB to the %eax register. 0xB is the number of the execve() system call in Linux.
+   2. The three arguments for the execve() function call are set up in the subsequent three instructions (the two lea instructions and the mov instruction). The data for these arguments is located on the stack, just before the exploit code.
+   3. The int $0x50 instruction is used to invoke execve(), which results in the execution of the Linux calendar program, as shown in Figure 2.15.

![](bbox=[0.08, 0.3, 0.92, 0.58])

# Figure 2.15. Linux calendar program

The call to the fgets function is not susceptible to a buffer overflow, but the call to strcpy() is, as shown in the modified IsPasswordOK program that follows:

Click here to view code image

```
01 char buffer[128];
02
03 _Bool IsPasswordOK(void) {
04     char Password[12];
05
06     fgets(buffer, sizeof(buffer), stdin);
07     if (buffer[ strlen(buffer) - 1] == '\n')
08         buffer[ strlen(buffer) - 1] = 0;
09     strcpy(Password, buffer);
10
11     return 0 == strcmp(Password, "goodpass");
12 }
13
14 int main(void) {
15     _Bool PwStatus;
16
17     puts("Enter password:");
18     PwStatus = IsPasswordOK();
19     if (!PwStatus) {
20         puts("Access denied");
21         exit(-1);
22     }
23     else
24         puts("Access granted");
```