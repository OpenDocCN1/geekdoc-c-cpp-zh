```
```
LOAD:05371079          xor     al, dl
LOAD:0537107B          stosb
LOAD:0537107C          dec     ecx
LOAD:0537107D          jnz     short loc_537105B
LOAD:0537107F loc_537107F:
LOAD:0537107F          popa
LOAD:05371080          popf
LOAD:05371081          retn
```
```

# **Listing 21-3: Main Burney decoding function**

Closer inspection reveals that this is not a typical function in that it begins by immediately popping the return address off the stack into the ESI register ❶. Recalling that the saved return address was 05371087h, and taking into account the initialization of EDI ❷, EBX ❸, and EDX ❹, our script grows to the following:

```
```
auto ecx, esi, edi, ebx, edx;
ecx = Dword(0x5371000);        //from instruction 0537103D
esi = 0x05371087;              //from instruction 05371048
edi = esi;                     //from instruction 05371049
ebx = Dword(0x5371004);        //from instruction 0537104B
edx = 0;                       //from instruction 05371059
```
```

Following these initializations, the function performs a test on the value contained in the EBX register ❺ before entering an outer loop ❻ and an inner loop ❼. The remaining logic of the function is captured in the following completed script. Within the script, comments are used to relate script actions to the corresponding actions in the preceding disassembly listing.

```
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
```
```