From there, you continue the execution until your code triggers the breakpoint. Because the setgroups() system call is triggered several times during boot, it is wise to activate this breakpoint only after the system has fully booted. When executing the malicious binary, you indeed end up at the breakpoint:

```
Breakpoint 2, 0x8017484a in sub_80174810 ()
(gdb) x/5i $pc | $cpsr.t
0x8017484d <sub_80174810+59>: blx 0x8006cdf0 <copyin>
0x8017484d <sub_80174810+63>: mov r8, r0
0x80174851 <sub_80174810+65>: cmnz r0,
0x80174888 <sub_80174810+124>:
0x80174853 <sub_80174810+67>: mov r0, r4
0x80174855 <sub_80174810+69>: bl 0x8016f3c0 <kauth_cred_proc_ref>
```

You can see that the breakpoint hit just before a call to the copyin() function, which is used inside the kernel to copy data from user space into kernel space. To understand what is going on, you can ask GDB for the parameters to copyin(), which are stored in the R0, R1, and R2 registers. In addition to that, you also ask for the stack-pointer $P and the saved stack-pointer in R7:

```
(gdb) i r r0 r1 r2 r7 sp
r0 0x2df8580 80320748
r1 0x2cd2bf20 -852705504
r2 0x200 512
r7 0xcd2bcbf7 -852705417
sp 0xcd2bcbf20 -852705504
```

This shows that the call to copyin() will copy 512 bytes from the user space stack into the kernel stack space. You can also see that copying 512 bytes will overflow the kernel stack buffer, because the saved stack-pointer in r7 is only 92 bytes above the buffer.

# # Kernel Extensions and IOKit Drivers

iOS has no kernel extension binaries in the filesystem. However, this does not mean that iOS does not support the concept of kernel extensions. Instead, all the required kernel extensions are prelinked into the kernelcache binary. This means special segments are added to the kernelcache binary called __PRELINK_TEXT, __PRELINK_INFO, and __PRELINK_STATE. These segments contain all the loaded kernel extensions and additional metadata about them. Working on or with the iOS kernel extensions therefore requires tools to handle the additional Mach-O binaries within the kernelcache. Earlier versions of Hex-Rays' IDA Pro toolkit could not deal with these prelinked kernel extensions by default, and required help from an IDAPython script that searched for all the KEXT binaries inside the kernelcache and added additional segments to the IDA database. The output of this script is shown in Figure 9-1. With the release of version 6.2 of IDA, these files are now handled by default.