
We add them to our pseudo-code table:

| eax := address a | lea eax, a |
| --- | --- |
| [eax] := 1 ; [a] = 1 | mov [eax], 1 |
| ebx := address b | lea ebx, b |
| [ebx] := 1 ; [b] = 1 | mov [ebx], 1 |
| [ebx] := [ebx] + [eax] ; [b] = 2 | mov eax, [eax] |
| | add [ebx],eax |
| [ebx] := [ebx] * 2 ; [b] = 4 | |

Now we execute these two instructions (we remind that the output of `t` command shows the next instruction to be executed when we use `t` command again):

```
[From the previous output]
eax=00453044 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401030 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
PointersProject!main+0x30:
00401030 mov eax,dword ptr [eax] ds:0023:00453044=00000001
0:000> t
eax=00000001 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401032 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
PointersProject!main+0x32:
00401032 add dword ptr [ebx],eax ds:0023:00453040=00000001
0:000> t
eax=00000001 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401034 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
PointersProject!main+0x34:
00401034 inc eax
```

We also check the memory location of b variable to see that it really changed its value:

```
0:000> dc PointersProject!b 11
00453040 00000002 ....
```

All this corresponds to a memory layout shown in Picture x86.4.4.

![](img/05e7aa1d2978b09bed405ae37ede5062_67_0.png)

Picture x86.4.4

## Multiplying Numbers Using Pointers

Our next pseudo-code statement does multiplication:

```
[ebx] := [ebx] * 2
```

This statement means that we multiply contents of the memory whose address is stored in EBX register by 2. In C or C++ language we write similar expression as the addition statement we have seen in the previous section (note that we have two distinct meanings of “*” operator, pointer dereference and multiplication):

```
*pb = *pb * 2; // or
*pb *= 2;
```

The latter is a shorthand notation. In assembly language, we use instruction IMUL (Integer MULtiply)

```
imul [ebx]
```

This instruction is equivalent to the following pseudo-code:

```
eax := [ebx] * eax
```

Therefore, we have to put 2 into EAX register, but we already have 1 in EAX, so we use INC EAX instruction before IMUL to increment EAX by 1.

In WinDbg disassembly output we would see this:

```
00401034        inc       eax
00401035        imul      byte ptr [ebx]
00401037        mov       dword ptr [ebx],eax
```

We add instructions to our pseudo-code table:

| Pseudo-code | Assembly |
| :--- | :--- |
| eax := address a | lea eax, a |
| [eax] := 1 ; [a] = 1 | mov [eax], 1 |
| ebx := address b | lea ebx, b |
| [ebx] := 1 ; [b] = 1 | mov [ebx], 1 |
| [ebx] := [ebx] + [eax] ; [b] = 2 | mov eax, [eax] |
| | add [ebx],eax |
| [ebx] := [ebx] * 2 ; [b] = 4 | inc eax |
| | imul [ebx] |
| | mov [ebx],eax |

Now we execute these three instructions (we remind that the output of `t` command shows the next instruction to be executed when we use `t` command again):

```
[From the previous output]
eax=00000001 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401034 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
PointersProject!main+0x34:
00401034 inc eax
0:000> t
eax=00000002 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401035 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
PointersProject!main+0x35:
00401035 imul byte ptr [ebx] ds:0023:00453040=02
```

```
0:000> t
eax=00000004 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401037 esp=0012fea0 ebp=0012ff6c iopl=0         nv up ei pl nz na po nc
cs=001b ss=0023 ds=0022 es=0023 fs=003b gs=0000             efl=00000202
PointersProject!main+0x37:
00401037 mov     dword ptr [ebx],eax   ds:0023:00453040=00000002
```

```
0:000> t
eax=00000004 ebx=00453040 ecx=00000000 edx=00000000 esi=01b841d0 edi=0012ff6c
eip=00401039 esp=0012fea0 ebp=0012ff6c iopl=0         nv up ei pl nz na po nc
cs=001b ss=0023 ds=0022 es=0023 fs=003b gs=0000             efl=00000202
PointersProject!main+0x39:
00401039 xor     eax,eax
```

We check again the memory location of b variable to see that it really changed its value:

```
0:000> dc PointersProject!b 11
00453040  00000004               ....
```

All this corresponds to a memory layout shown in Picture x86.4.5.

| Memory Location | Value | Register | Value |
|---|---|---|---|
| | 0 | EBX | 453040 |
| Location: b (Address 00453040) | 4 | | |
| | | EAX | 4 |
| Location: a (Address 00453044) | 1 | | |
| | 0 | EDX | 0 |
| | 0 | | |

Picture x86.4.5

## Chapter x86.5: Bytes, Words, and Double Words

### Using Hexadecimal Numbers

If we want to use hexadecimal numbers in C language we prefix them with **0x**, for example:

```
a = 12; // 12dec
a = 0xC; // C hex
```

In WinDbg disassembly, output and when entering commands numbers are interpreted as hexadecimal by default although we can still prefix them with **0x**. If we want a number to be interpreted as decimal we prefix it with **0n**, for example:

```
mov [a], 0n12
mov [a], C
mov [a], 0xC
```

or the suffix 'h' is used to disambiguate between decimal and hexadecimal, for example:

```
mov [a], 52h
```

### Byte Granularity

Picture x86.5.1 shows the difference between bytes, words and double words in terms of byte granularity. We see that each successive size is the double of the previous. There are also quad words with the size of 8 bytes.

| Byte | Byte |
| Word | Byte | Byte |
| Double Word | Byte | Byte | Byte | Byte |

Picture x86.5.1

### Bit Granularity

Every byte consists of 8 bits. Every bit has a value of 0 or 1. Here are some examples of bytes, words and double words shown as bit strings (we can also see clearly the correspondence between 4-bit sequences and hexadecimal numbers, Table x86.3.1):

- Byte
  - C / C++: unsigned char
  - Windows definitions: BYTE, UCHAR
  - 8 bits
  - Values 0dec - 255dec or 0hex - FFhex
  - Example: 12dec 00001100bin 0Chex
- Word
  - C / C++: unsigned short
  - Windows definitions: USHORT, WORD
  - 16 bits
  - Values 0dec - 65535dec or 0hex - FFFFhex
  - Example: 0000000000001100bin 000Chex
- Double word
  - C / C++: unsigned int, unsigned, unsigned long
  - Windows definitions: DWORD, UINT, ULONG
  - 32 bits
  - Values 0dec - 4294967295dec or 0hex - FFFFFFFFhex
  - Example: 00000000000000000000000000001100bin 0000000Chex
  - 0000000Chex

### Memory Layout

The minimum addressable element of memory is byte. The maximum addressable element is a double word or dword on 32-bit machines and a quad word or qword on 64-bit machines. All general registers are 32-bit on 32-bit processors or presented as such when the 32-bit mode is emulated on 64-bit processors and can contain double word value. Picture x86.5.2 shows typical memory layout, and Picture x86.5.3 shows byte layout of some general CPU registers.

![](img/05e7aa1d2978b09bed405ae37ede5062_75_0.png)

Picture x86.5.2

EAX Byte Byte Byte Byte
EBX Byte Byte Byte Byte
ECX Byte Byte Byte Byte
EDX Byte Byte Byte Byte

## Chapter x86.6: Pointers to Memory

### Pointers Revisited

The pointer is a memory cell or a register that contains the address of another memory cell. Memory pointers have their own addresses because they are memory cells too. On 32-bit Windows, pointers are always 32-bit. On 64-bit Windows, pointers are 64-bit except in emulation mode when executing 32-bit applications and services.

### Addressing Types

As we have seen in Chapter x86.5, memory cells can be of one byte, word or double-word sizes. Therefore, we can have a pointer to a byte (byte ptr), a pointer to a word (word ptr), and a pointer to a double word (dword ptr). WinDbg disassembly output in Chapter x86.4 has byte ptr and dword ptr prefixes in instructions involving pointers to memory.

Here are some illustrated examples:

```
mov byte ptr [eax], 0xFF
```

The layout of memory before instruction execution is shown in Picture x86.6.1 and the layout of memory after execution is shown in Picture x86.6.2.

```
mov word ptr [eax], 0xFF
mov dword ptr [eax], 0xFF
```

The layout of memory before instruction execution is shown in Picture x86.6.3 and the layout of memory after execution is shown in Picture x86.6.4. We can see that although we specify just one byte 0xFF as a source operand to MOV instruction it replaces all other 3 bytes of a double word in memory because we specify the destination as a pointer to 4 bytes and 0xFF is really 0x000000FF as a double word. So we need to specify dword ptr prefix to disambiguate moving a double word value from moving a byte value. In the following equivalent instruction we don't need to specify dword ptr prefix:

```
mov [eax], 0x000000FF
```
