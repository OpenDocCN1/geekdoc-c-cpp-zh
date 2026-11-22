```
00000000`0012fed8 00000001`40007862 SimpleStack!main+0x12
00000000`0012fee0 00000000 00000001
00000000`0012fee8 00000000 000000011
00000000`0012fef0 00000000`0012ff18
```

The current value of RIP points to func3 and return addresses on the stack are shown in bold. WinDbg is able to reconstruct the following call stack or stack trace:

```
0:000> k
Child-SP          RetAddr           Call Site
00000000`0012fe78 00000001`40007839 SimpleStack!func3+0x2 [c:\dumps\wdfp-x64\simplestack\func3.c @ 5]
00000000`0012fe80 00000001`40007849 SimpleStack!func2+0x9 [c:\dumps\wdfp-x64\simplestack\func2.c @ 6]
00000000`0012fe88 00000001`40007862 SimpleStack!func1+0x9 [c:\dumps\wdfp-x64\simplestack\func.c @ 6]
00000000`0012fee0 00000001`40007862 SimpleStack!main+0x12 [c:\dumps\wdfp-x64\simplestack\simplestack.c @ 6]
00000000`0012ff10 00000000`7742be3d SimpleStack! __tmainCRTStartup+0x235 [f:\sp\vctools\crt_bld\self_64_amd64\crt\src\crt0.c @ 327]
00000000`0012ff60 00000000`77636a51 kernel32!BaseThreadInitThunk+0xd
00000000`0012ff90 00000000`00000000 ntdll!RtlUserThreadStart+0x1d
```

We can use kl command to remove source code line output from the stack trace:

```
0:000> kl
Child-SP          RetAddr           Call Site
00000000`0012fe78 00000001`40007839 SimpleStack!func3+0x2
00000000`0012fe80 00000001`40007849 SimpleStack!func2+0x9
00000000`0012fe88 00000001`40007862 SimpleStack!func1+0x9
00000000`0012fee0 00000001`40007862 SimpleStack!main+0x12
00000000`0012ff10 00000000`7742be3d SimpleStack! __tmainCRTStartup+0x235
00000000`0012ff60 00000000`77636a51 kernel32!BaseThreadInitThunk+0xd
00000000`0012ff90 00000000`00000000 ntdll!RtlUserThreadStart+0x1d
```