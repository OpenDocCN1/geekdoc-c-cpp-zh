![](bbox=[0.16, 0.12, 0.84, 0.31])

**FIGURE 6.39**
Compiler report for the device memory allocation related to the AES encryption and decryption kernel functions.

+   • The only major addition to the `rijndaelGPUEncrypt()` kernel compared to the original `rijndaelEncrypt()` function is the code calculating the location of the data that a thread should operate upon on lines 34–39. The thread ID calculation assumes a configuration of a 1D grid of 1D blocks. Once the grid-wide thread ID is established on line 34, a simple multiplication by 4 (the number of 32-bit integers per block) produces the `data` array offset to be used for input/output.

Listing 6.52: Major parts of the AES encryption CUDA implementation. Only the changes affecting the reference implementation code are shown. Also, the parts related to decryption are omitted for brevity.

```
// File : AES_MPI/rijndael_device.cu

__constant__ u32 Te0[256] = {
0x63636363u, 0x7c7c7c7cu, 0x77777779u, 0x7f7b7b8du, . . };

__constant__ u32 Te1[256] = {
0xa5a5a5a5u, 0x84f8f87cu, 0x99eeee777u, 0x8dfd6f7b7u, . . };

__constant__ u32 Te2[256] = {
0x63636363u, 0x7c7c7c7cu, 0x77797779u, 0x7b7bdf6f7bu, . . };

__constant__ u32 Te3[256] = {
0x63636363u, 0x7c7c7c7cu, 0x77777779u, 0x7b7bdf6f7bu, . . };

__constant__ u32 Te4[256] = {
0x63636363u, 0x7c7c7c7cu, 0x77777777u, 0x7b7b7b7b7u, . . };

. . .

__constant__ u32 d_rk[RKLENGTH (256)]; // allocate the maximum <-
possible needed space for the expanded key
```