
```c
#define PUTU32(ciphertext, st) { (ciphertext)[0] = (u8)((st) >> 24); \
   (ciphertext)[1] = (u8)((st) >> 16); \
   (ciphertext)[2] = (u8)((st) >> 8); \
   (ciphertext)[3] = (u8)(st); }
void rijndaelEncrypt(const u32 *rk, int rounds, const u8 plaintext[16], u8 ciphertext[16])
{
   u32 s0, s1, s2, s3, t0, t1, t2, t3;
   .
   .
   /* map byte array block to cipher state
   * and add initial round key: */
   s0 = GETU32(plaintext) ^ rk[0];
   s1 = GETU32(plaintext + 4) ^ rk[1];
   s2 = GETU32(plaintext + 8) ^ rk[2];
   s3 = GETU32(plaintext + 12) ^ rk[3];
#ifdef FULL_UNROLL
/* round 1: */
   t0 = Te0[s0 >> 24] ^ Te1[(s1 >> 16) & 0xff] ^ Te2[(s2 >> 8) & 0xff] ^
   Te3[s3] ^ rk[4];
   t1 = Te0[s1 >> 24] ^ Te1[(s2 >> 16) & 0xff] ^ Te2[(s3 >> 8) & 0xff] ^
   Te3[s0] ^ rk[5];
   t2 = Te0[s2 >> 24] ^ Te1[(s3 >> 16) & 0xff] ^ Te2[(s0 >> 8) & 0xff] ^
   Te3[s1] ^ rk[6];
   t3 = Te0[s3 >> 24] ^ Te1[(s0 >> 16) & 0xff] ^ Te2[(s1 >> 8) & 0xff] ^
   Te3[s2] ^ rk[7];
/* round 2: */
   s0 = Te0[t0 >> 24] ^ Te1[(t1 >> 16) & 0xff] ^ Te2[(t2 >> 8) & 0xff] ^
   Te3[t3] ^ rk[8];
   s1 = Te0[t1 >> 24] ^ Te1[(t2 >> 16) & 0xff] ^ Te2[(t3 >> 8) & 0xff] ^
   Te3[t0] ^ rk[9];
   s2 = Te0[t2 >> 24] ^ Te1[(t3 >> 16) & 0xff] ^ Te2[(t0 >> 8) & 0xff] ^
   Te3[t1] ^ rk[10];
   s3 = Te0[t3 >> 24] ^ Te1[(t0 >> 16) & 0xff] ^ Te2[(t1 >> 8) & 0xff] ^
   Te3[t2] ^ rk[11];
/* round 3: */
   t0 = Te0[s0 >> 24] ^ Te1[(s1 >> 16) & 0xff] ^ Te2[(s2 >> 8) & 0xff] ^
   Te3[s3] ^ rk[12];
   t1 = Te0[s1 >> 24] ^ Te1[(s2 >> 16) & 0xff] ^ Te2[(s3 >> 8) & 0xff] ^
   Te3[s0] ^ rk[13];
   t2 = Te0[s2 >> 24] ^ Te1[(s3 >> 16) & 0xff] ^ Te2[(s0 >> 8) & 0xff] ^
   Te3[s1] ^ rk[14];
   t3 = Te0[s3 >> 24] ^ Te1[(s0 >> 16) & 0xff] ^ Te2[(s1 >> 8) & 0xff] ^
   Te3[s2] ^ rk[15];
/* round 4: */
   .
   .
   s0 = (t4d[(t0 >> 24)] & 0xff000000) ^
        (t4d[(t1 >> 16) & 0xff] & 0x00ff0000) ^
        (t4d[(t2 >> 8) & 0xff] & 0x0000ff00) ^
        (t4d[t3] & 0xff) & 0x000000ff ^
        rk[0];
PUTU32(ciphertext, s0);
s1 = (t4d[(t1 >> 24)] & 0xff000000) ^
     (t4d[(t2 >> 16) & 0xff] & 0x00ff0000) ^
     (t4d[(t3 >> 8) & 0xff] & 0x0000ff00) ^
     (t4d[t0] & 0xff) & 0x000000ff ^
     rk[1];
PUTU32(ciphertext + 4, s1);
}
}
```

The above snippet exposes the key features of the reference implementation code that we can use to create an efficient CUDA derivative:

- The state of the algorithm (the 16 bytes) is read in four variables s0, s1, s2, and s3 (lines 45–48). The state is updated by exchanging these values between the s? and t? variables, as shown on lines 52–65.

- The two operations that constitute each round of AES are performed via five lookup tables Te0[] to Te4[], each made up of 256 32-bit unsigned integers (lines 5–23). The decoding process employs five tables (not shown above) also of the same size as the ones used in encoding.

- The GETU32 and PUTU32 macros ensure that the data are treated as if they were processed in a big-endian architecture.

The sample encrypt.c file from the AES reference implementation reveals the sequence that should be followed for the encryption of a set of data (see Listing 6.51).

Listing 6.51: Part of a main() function that highlights the sequence of calls required for encrypting a set of data, using the AES reference implementation.

```c
// File : AES_API/Rijndael_Original/encrypt.c
...
int main(int argc, char **argv)
{
    unsigned long rk[RKLENGTH(KEYBITS)]; // expanded key
    unsigned char key[KEYLENGTH(KEYBITS)]; // encryption key
    int i;
    int nrounds;
    ...
    nrounds = rijndaelSetupEncrypt(rk, key, 256); // key expansion
    while ((feof(stdin)) // while there are more input data
    {
        // read a 16-byte block
        unsigned char plaintext[16];
        unsigned char ciphertext[16];
        int j;

for (j = 0; j < sizeof(plaintext); j++)
{
    int c = getchar();
    if (c == EOF)
    break;
    plaintext[j] = c;
}

if (j == 0)
break;

for (; j < sizeof(plaintext); j++) // replace any missing data <-
plaintext[j] = ' ';

rijndaelEncrypt(rk, rounds, plaintext, ciphertext); // encrypt <-
plaintext block

if (fwrite(ciphertext, sizeof(ciphertext), 1, output) != 1)
{
    fclose(output);
    fputs("File write error", stderr);
    return 1;
}

fclose(output);
}
```

In the following paragraphs we describe three AES implementations: two stand-alone and one cluster-based. The compilation of the sources can be done via the provided makefile in the AES_MPI directory. The details of how the makefile is put together can be found in Appendix E.3. Also, a short description of the files used in the following sections and the dependencies between them are shown in Fig. 6.38.

## 6.15.2.1 Version #1: The case of a stand-alone GPU machine

Our ultimate goal is the development of a solution capable of utilizing a cluster of GPUs for AES encryption. This can be a tall order however, as the detection of bugs can become a daunting task. For this reason, we set as our first stepping stone the development of a stand-alone GPU solution. A working CUDA program subsequently allows us to narrow down any required debugging efforts on the MPI-side only.

The characteristics identified in the previous section allow us to develop a CUDA solution that minimizes access to global memory for the input and output data and maximizes the memory subsystem throughput by using cached constant memory and registers.

The primary components of the kernel solution, as shown in Listing 6.52, are:

- Constant memory is utilized for holding the tables that are used for speeding up the encoding and decoding processes. The total constant memory requirements sum up to a little over 10 KiB if one factors in the ten 1-KiB tables and the memory where the expanded encryption/decryption key is stored (array defined
![](img/3bb2d26f75394d1c5a3c31f11b290faf_579_0.png)
on line 20). However, during encryption only half of this is necessary, making the 8 KiB constant memory cache more than sufficient.

- The automatic variables used in `rijndaelGpuEncrypt()` need only a small number of registers per thread. The `nvcc` compiler driver automatically places the `s?` and `t?` variables on registers, as the output in Fig. 6.39 reveals.

- The signature of the `rijndaelGpuEncrypt()` kernel is substantially different from the one used by the `rijndaelEncrypt()` reference function, although they both operate on a single 16-byte block. The reasons are:
  - In order to avoid the overhead of allocating a separate memory region for the output data, the input data are just overwritten upon the completion of the encryption/decryption.
  - The type of the input array is changed from `unsigned char` to `unsigned int` in order to reduce the global memory access overhead by performing one 32-bit instead of four 8-bit accesses. Especially for the latter part, the `GETU32` and `PUTU32` macros are replaced by the `RESHUFFLE` macro (defined on line 22), which is functionally identical but operates on a 32-bit integer variable instead of a four-element array of characters.

- The expanded or rounds key is stored in constant memory so it can be reused through a series of kernel invocations. The `d_rk` array defined on line 20 is used to hold the rounds key. This array should be initialized by the host prior to calling the encryption/decryption kernels.

- Finally, as the kernel is executed by a bunch of threads operating collectively on multiple 16-byte blocks, the size of the input array in bytes is also supplied in the form of the `N` parameter (line 28).

![](img/3bb2d26f75394d1c5a3c31f11b290faf_580_0.png)

**FIGURE 6.39**
Compiler report for the device memory allocation related to the AES encryption and decryption kernel functions.

- The only major addition to the `rijndaelGPUEncrypt()` kernel compared to the original `rijndaelEncrypt()` function is the code calculating the location of the data that a thread should operate upon on lines 34–39. The thread ID calculation assumes a configuration of a 1D grid of 1D blocks. Once the grid-wide thread ID is established on line 34, a simple multiplication by 4 (the number of 32-bit integers per block) produces the `data` array offset to be used for input/output.

Listing 6.52: Major parts of the AES encryption CUDA implementation. Only the changes affecting the reference implementation code are shown. Also, the parts related to decryption are omitted for brevity.

```c
// File : AES_MPI/rijndael_device.cu

__constant__ u32 Te0[256] = {
0x63636363u, 0x7c7c7c7cu, 0x77777779u, 0x7f7b7b8du, . . };

__constant__ u32 Te1[256] = {
0xa5a5a5a5u, 0x84f8f87cu, 0x99eeee77u, 0x8dfd6f7b7u, . . };

__constant__ u32 Te2[256] = {
0x63636363u, 0x7c7c7c7cu, 0x77777779u, 0x7b7bdf6f7bu, . . };

__constant__ u32 Te3[256] = {
0x63636363u, 0x7c7c7c7cu, 0x77777779u, 0x7b7bdf6f7bu, . . };

__constant__ u32 Te4[256] = {
0x63636363u, 0x7c7c7c7cu, 0x77777777u, 0x7b7b7b7bu, . . };

. . .

__constant__ u32 d_rk[RKLENGTH(256)]; // allocate the maximum <-
possible needed space for the expanded key
```
