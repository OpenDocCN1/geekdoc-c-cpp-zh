
We repeat our disassembly command as shown in Picture x86.2.11.

![](img/05e7aa1d2978b09bed405ae37ede5062_45_0.png)

Picture x86.2.11

We repeat the part of the formatted disassembly output here that corresponds to our C++ code where we removed source code line numbers and left only the first 8 digits of memory addresses, for example, 0042d67e is the same as 00000000`0042d67e:

```
0042d67e mov dword ptr [ArithmeticProject!Cla (00494604)],1
0042d688 mov dword ptr [ArithmeticProject!Cla (00494600)],1
0042d692 mov eax,dword ptr [ArithmeticProject!Clb (00494600)]
0042d697 add eax,dword ptr [ArithmeticProject!Cla (00494604)]
0042d69d mov dword ptr [ArithmeticProject!Clb (00494600)],eax
0042d6a2 mov eax,dword ptr [ArithmeticProject!Cla (00494604)]
0042d6a7 add eax,1
0042d6aa mov dword ptr [ArithmeticProject!Cla (00494604)],eax
0042d6af mov eax,dword ptr [ArithmeticProject!Cla (00494604)]
0042d6b4 imul eax,dword ptr [ArithmeticProject!Clb (00494600)]
0042d6bb mov dword ptr [ArithmeticProject!Clb (00494600)],eax
```

We can directly translate it to bare assembly code we used in the previous chapter and put corresponding pseudo-code in comments:

```
mov [a], 1 ; [a] := 1
mov [b], 1 ; [b] := 1
mov eax, [b] ; [b] := [b] + [a]
add eax, [a] ;
mov [b], eax ;
add eax, 1 ; [a] := [a] + 1
mov [a], eax ;
mov eax, [a] ; [b] := [b] * [a]
imul eax, [b] ;
mov [b], eax ;
```

## WinDbg Disassembly Output – Release Executable

If we repeat the same procedure for an executable located under ArithmeticProjectC\Release subfolder we get the following output:

```
ArithmeticProjectC!main:
00401000 mov     dword ptr [ArithmeticProjectC!a (0040acc4)],2
0040100a mov     dword ptr [ArithmeticProjectC!b (0040acc0)],4
```

This corresponds to the following pseudo-code:

```
mov [a], 2 ; [a] := 2
mov [b], 4 ; [b] := 4
```

What happened to all our assembly code in this Release executable? If we observe, this code seems to be directly placing the end result into [b]. Why is this happening? The answer lies in a compiler optimization. When the code is compiled in Release mode, Visual C++ compiler is able to calculate the final result from the simple C source code itself and generate code only necessary to update corresponding memory locations.

## Chapter x86.3: Number Representations

### Numbers and Their Representations

Imagine a herder in ancient times trying to count his sheep. He has a certain number of stones (twelve):

![](img/05e7aa1d2978b09bed405ae37ede5062_49_0.png)

However he can only count up to three and arranges the total into groups of three:

![](img/05e7aa1d2978b09bed405ae37ede5062_49_1.png)

The last picture is a representation (a kind of notation) of the number of stones. We have one group of three groups of three stones plus a separate group of three stones. If he could count up to ten, we would see the different representation of the same number of stones. We would have one group of ten stones and another group of two stones.

### Decimal Representation (Base Ten)

Let's now see how twelve stones are represented in arithmetic notation if we can count up to ten.
We have one group of ten numbers plus two:

```
12_dec = 1 * 10 + 2 or 1 * 10^1 + 2 * 10^0
```

Here is another exercise with one hundred and twenty three stones. We have 1 group of ten
by ten stones, another group of 2 groups of ten stones and the last group of 3 stones:

```
123_dec = 1 * 10*10 + 2 * 10 + 3 or 1 * 10^2 + 2 * 10^1 + 3 * 10^0
```

We can formalize it in the following summation notation:

```
N_dec = a_n * 10^n + a_{n-1} * 10^{n-1} + ... + a_2 * 10^2 + a_1 * 10^1 + a_0 * 10^0  0 <= a_i <= 9
```

Using the summation symbol we have this formula:

```
N_dec = \sum_{i=0}^{n} a_i * 10^i
```

### Ternary Representation (Base Three)

Now we come back to our herder's example of twelve stones. We have 1 group of three by three stones, 1 group of three stones and an empty (0) group (which is not empty if we have one stone only or have thirteen stones instead of twelve). We can write down the number of groups sequentially: 110. Therefore 110 is a ternary representation (notation) of twelve stones, and it is equivalent to 12 written in decimal notation:

```
12_dec = 1*3^2 + 1*3^1 + 0*3^0

N_dec = a_n*3^n + a_{n-1}*3^{n-1} + ... + a_2*3^2 + a_1*3^1 + a_0*3^0   a_i = 0 or 1 or 2

N_dec = \sum_{i=0}^{n} a_i * 3^i
```

### Binary Representation (Base Two)

In the case of counting up to 2 we have more groups for twelve stones: **1100**. Therefore 1100 is a binary representation (notation) for 12 in decimal notation:

```
12_dec = 1*2^3 + 1*2^2 + 0*2^1 + 0*2^0
```

```
123_dec = 1*2^6 + 1*2^5 + 1*2^4 + 1*2^3 + 0*2^2 + 1*2^1 + 1*2^0 or 1111011_2
```

```
N_dec = a_n*2^n + a_{n-1}*2^{n-1} + ... + a_2*2^2 + a_1*2^1 + a_0*2^0   a_i = 0 or 1
```

```
N_dec = \sum_{i=0}^{n} a_i * 2^i
```

### Hexadecimal Representation (Base Sixteen)

If we can count up to sixteen, twelve stones fit in one group but we need more symbols: A, B, C, D, E, and F for ten, eleven, twelve, thirteen, fourteen, and fifteen respectively:

```
12_dec = C in hexadecimal representation (notation)
123_dec = 7B_hex
123_dec = 7*16^1 + 11*16^0

N_dec = \sum_{i=0}^{n} a_i * 16^i
```

### Why Hexadecimals are used?

Consider this number written in binary notation: 110001010011_2. Its equivalent in decimal notation is 3155:

```
3155_dec = 1*2^11 + 1*2^10 + 0*2^9 + 0*2^8 + 0*2^7 + 1*2^6 + 0*2^5 + 1*2^4 + 0*2^3 + 0*2^2 + 1*2^1 + 1*2^0
```

Now we divide the binary number digits into groups of four and write them down in decimal and hexadecimal notation:

```
1100|0101|0011
12_dec 5_dec 3_dec
C_hex 5_hex 3_hex
```

We see that hexadecimal notation is more compact because every four binary digit group number corresponds to one hexadecimal number. Table x86.3.1 lists hexadecimal equivalents for every four binary digit combination.

In WinDbg and other debuggers memory addresses are displayed in hexadecimal notation.

| Binary | Decimal | Hexadecimal |
|---|---|---|
| 0000 | 0 | 0 |
| 0001 | 1 | 1 |
| 0010 | 2 | 2 |
| 0011 | 3 | 3 |
| 0100 | 4 | 4 |
| 0101 | 5 | 5 |
| 0110 | 6 | 6 |
| 0111 | 7 | 7 |
| 1000 | 8 | 8 |
| 1001 | 9 | 9 |
| 1010 | 10 | A |
| 1011 | 11 | B |
| 1100 | 12 | C |
| 1101 | 13 | D |
| 1110 | 14 | E |
| 1111 | 15 | F |

Table x86.3.1

## Chapter x86.4: Pointers

### A Definition

The concept of a pointer is one of the most important to understand thoroughly to master Windows debugging. By definition, a pointer is a memory cell or a processor register that contains the address of another memory cell as shown in Picture x86.4.1. It has its own address as any memory cell. Sometimes a pointer is called an indirect address (vs. direct address, the address of a memory cell). Iteratively we can define another level of indirection and introduce a pointer to a pointer as a memory cell or a processor register that contains the address of another memory cell that contains the address of another memory cell and so on.

![](img/05e7aa1d2978b09bed405ae37ede5062_56_0.png)

Picture x86.4.1

### “Pointers” Project: Memory Layout and Registers

In our debugging project, we have two memory addresses (locations), “a” and “b”. We can think about “a” and “b” as names of addresses (locations). We remind that notation [a] means contents at the memory address (location) “a”.

We also have registers EAX and EBX as pointers to “a” and “b”. These registers contain addresses of “a” and “b” respectively. The notation [EAX] means contents of a memory cell whose address is in register EAX.

In C and C++ languages we declare and define pointers to “a” and “b” as:

```
int *a, *b;
```

Our project memory layout before program execution is shown in Picture x86.4.2.

![](img/05e7aa1d2978b09bed405ae37ede5062_57_0.png)

Picture x86.4.2.

### “Pointers” Project: Calculations

In order to understand pointers better from low level assembly language perspective we perform our old arithmetic calculations from Chapter x86.1 using pointers to memory instead of direct memory addresses:

```
eax := address a
[eax] := 1 ; [a] = 1
ebx := address b
[ebx] := 1 ; [b] = 1
[ebx] := [ebx] + [eax] ; [b] = 2
[ebx] := [ebx] * 2 ; [b] = 4
```
