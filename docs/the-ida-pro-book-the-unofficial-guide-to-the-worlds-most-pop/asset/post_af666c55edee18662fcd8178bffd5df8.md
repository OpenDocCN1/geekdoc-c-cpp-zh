
# Listing 21-3: Main Burneye decoding function

Closer inspection reveals that this is not a typical function in that it begins by immediately popping the return address off the stack into the ESI register ❶. Recalling that the saved return address was 05371087h, and taking into account the initialization of EDI ❷, EBX ❸, and EDX ❹, our script grows to the following:

```
auto ecx, esi, edi, ebx, edx;
ecx = Dword(0x5371000);        //from instruction 0537103D
esi = 0x05371087;              //from instruction 05371048
edi = esi;                     //from instruction 05371049
ebx = Dword(0x5371004);        //from instruction 0537104B
edx = 0;                       //from instruction 05371059
```

Following these initializations, the function performs a test on the value contained in the EBX register ❺ before entering an outer loop ❻ and an inner loop ❼. The remaining logic of the function is captured in the following completed script. Within the script, comments are used to relate script actions to the corresponding actions in the preceding disassembly listing.

```
auto ecx, esi, edi, ebx, edx, eax, cf;
ecx = Dword(0x5371000);        //from instruction 0537103D
esi = 0x05371087;              //from instruction 05371048
edi = esi;                     //from instruction 05371049
ebx = Dword(0x5371004);        //from instruction 0537104B
if (ebx != 0) {                //from instructions 05371051 and 05371053
    edx = 0;                   //from instruction 05371059
    do {
        eax = 8;               //from instruction 0537105B
        do {
            //IDC does not offer an equivalent of the x86 shrd instruction so we
            //need to derive the behavior using several operations
            edx = (edx >> 1) & 0x7FFFFFFF;   //perform unsigned shift right one bit
            cf = ebx & 1;                    //remember the low bit of ebx
            if (cf == 1) {                   //cf represents the x86 carry flag
                edx = edx | 0x80000000;      //shift in the low bit of ebx if it is 1
            }
            ebx = (ebx >> 1) & 0x7FFFFFFF;   //perform unsigned shift right one bit
            if (cf == 1) {                   //from instruction 05371066
                ebx = ebx ^ 0xC0000057;      //from instruction 0537106C
            }
            eax--;                           //from instruction 05371072
        } while (eax != 0);                  //from instruction 05371073
        edx = (edx >> 24) & 0xFF;   //perform unsigned shift right 24 bits
        eax = Byte(esi++);          //from instruction 05371078
        eax = eax ^ edx;            //from instruction 05371079
        PatchByte(edi++, eax);      //from instruction 05371078
        ecx--;
    } while (ecx != 0);
}
```

There are two minor points to raise with this example. First, the right shift operator (>>) in IDC performs signed shifts (meaning that the sign bit is replicated into the most significant bit), while the x86 shr and shrd instructions perform unsigned shifts. In order to emulate an unsigned right shift in IDC, we must clear all bits that have been shifted in from the left, as is done at ❶ and ❷. The second point involves the choice of an appropriate data size and variable to properly implement the x86 lodsb (load string byte) and stosb (store string byte) instructions. These instructions write to (lodsb) and read from (stosb) the low-order 8 bits of the EAX register,31 leaving the upper 24 bits unchanged. In IDC, there is no way to partition a variable into bit-sized portions other than using various bitwise operations to mask off and recombine portions of the variable. Specifically, in the case of the lodsb instruction, a more faithful emulation would read as follows:

```
eax = (eax & 0xFFFFFF00) | (Byte(esi++) & 0xFF);
```

This example first clears the low 8 bits of the EAX variable and then merges in the new value for the low 8 bits using an OR operation. In the Burneye decoding example, we make note of the fact that the entire EAX register is set to 8 at the beginning of each outer loop, which has the effect of zeroing the upper 24 bits of EAX. As a result, we have elected to simplify our implementation of lodsb ❸ by ignoring the effect of the assignment on the upper 24 bits of EAX. No thought need be given to our implementation of stosb ❹, as the PatchByte function reads only from the low-order 8 bits of its input value (EAX in this case).

Following execution of the Burneye decoding IDC script, our database would reflect all of the changes that would normally not be observable until the obfuscated program was executed on a Linux system. If the de-obfuscation process was carried out properly, we are very likely to see many more legible strings within IDA’s Strings window. In order to observe this fact, you may need to refresh the Strings window content by closing and reopening the window or by right-clicking within the window, selecting Setup, and then clicking OK. Either action causes IDA to rescan the database for string content.

Remaining tasks include determining where the decoding function will return, given that it popped its return address in the very first instruction of the function, along with coaxing IDA to properly display the decoded byte values as instructions or data as appropriate. The Burneye decoding function ends with the following three instructions:

```
LOAD:0537107F        popa
LOAD:05371080        popf
LOAD:05371081        retn
```

Recall that the function began by popping its own return address, which means that the remaining stack values were set up by the caller. The popa and popf instructions used here are the counterparts to the pusha and pushf instructions used at the beginning of Burneye’s start routine, as shown here:

```
LOAD:05371035  start   proc near
LOAD:05371035          push    off_5372008
LOAD:0537103B          pushf
LOAD:0537103C          pusha
```

The net result is that the only value that remains on the stack is the one that was pushed at the first line of start ●. It is to this location that the Burneye decoding routine returns, and it is at this location that further analysis of the Burneye protected binary would need to continue.

The preceding example may make it seem like writing a script to decode or unpack an obfuscated binary is a relatively easy thing to do. This is true in the case of Burneye, which does not use a terribly sophisticated initial obfuscation algorithm. The de-obfuscation stub of more sophisticated utilities such as ASPack and tElock would require somewhat more effort to implement using IDC.

Advantages to script-based de-obfuscation include the fact that the binary being analyzed need never be executed and that it is possible to create a functional script without ever developing a complete understanding of the exact algorithm used to de-obfuscate the binary. This latter statement may seem counterintuitive, as it would seem that you would need to have a complete understanding of the de-obfuscation before you could emulate the algorithm using a script. Using the development process described here and in Chapter 15, however, all you really need is a complete understanding of each CPU instruction involved in the de-obfuscation process. By faithfully implementing each CPU action using IDC and properly sequencing each action according to the disassembly listing, you will have a script that mimics the program’s actions even if you do not fully comprehend the higher-level algorithm that those actions, as a whole, implement.

Disadvantages of using a script-based approach include the fact that the scripts are rather fragile. If a de-obfuscation algorithm changes as a result of an upgrade to a de-obfuscation tool or through the use of alternate command-line settings supplied to the obfuscation tool, it is quite likely that a script that had been effective against that tool will need to be modified accordingly. For example, it is possible to develop a generic unpacking script for use with binaries packed using UPX,32 but such a script requires constant tuning as UPX evolves.

31. The low-order 8 bits of the EAX register are also referred to as the AL register.
