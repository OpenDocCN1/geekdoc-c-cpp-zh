engineering, on the other hand, encompasses a broader range of techniques (obfuscation being one of them) designed to hinder analysis of an item. In the context of this book and the use of IDA, the items to which such anti-reverse engineering techniques may be applied are binary executable files (as opposed to source files or silicon chips, for example).

In order to consider the impact of obfuscation, and anti-reverse engineering techniques in general, on the use of IDA, it is first useful to categorize some of these techniques in order to understand exactly how each may manifest itself. It is important to note that there is no one correct way to categorize each technique, as the general categories that follow often overlap in their descriptions. In addition, new anti-reverse engineering techniques are under continuous development, and it is not possible to provide a single, all-inclusive list.

# Anti-Static Analysis Techniques

The primary purpose of anti-static analysis techniques is to prevent an analyst from understanding the nature of a program without actually running the program. These are precisely the types of techniques that target disassemblers such as IDA and are thus of greatest concern if IDA is your weapon of choice for reverse engineering binaries. Several types of anti-static analysis techniques are discussed here.

# Disassembly Desynchronization

One of the older techniques designed to frustrate the disassembly process involves the creative use of instructions and data to prevent the disassembly from finding the correct starting address for one or more instructions. Forcing the disassembler to lose track of itself in this manner usually results in a failed or, at a minimum, incorrect disassembly listing.

The following listing shows IDA's efforts to disassemble a portion of the Shiva¹ anti-reverse engineering tool:

```
```
LOAD:0A4B0D1          call    near ptr loc_0A4B0D6+1
LOAD:0A4B0D6
LOAD:0A4B0D6 loc_0A4B0D6:                          ; CODE XREF: start+11↓p
LOAD:0A4B0D6          mov     dword ptr [eax-73h], 0FFEBA40Ah
LOAD:0A4B0D6 start     endp
LOAD:0A4B0D6
LOAD:0A4B0D6
LOAD:0A4B0D6 loc_0A4B0D6:                          ; CODE XREF: LOAD:0A4B14C↓j
LOAD:0A4B0D6          loopne  loc_0A4B0BF
LOAD:0A4B0DF          mov     dword ptr [eax+56h], 5CDAB95h
LOAD:0A4B0E6          iret
LOAD:0A4B0E6 ;---------------------------------------------------------
LOAD:0A4B0E7          db 47h
LOAD:0A4B0E8          db 31h, 0FFh, 66h
```
```

1. Shawn Clowes and Neel Mehta first introduced Shiva at CanSecWest in 2003. See http://www.cansecwest.com/core03/shiva.ppt.