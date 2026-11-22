+   > You can enhance the optimization of auto-vectorization beyond the default behavior by explicitly using some additional options. In the following example, the example application is rebuilt to support AVX instructions, leading to a 10 percent improvement when the application is run on the Sandy Bridge laptop.

+   > If you run an application on a CPU that does not support the level of auto-vectorization you chose when it was built, the program will fail to start. The following error message will be displayed: `This program was not built to run on the processor in your system.`

+   > You can get the compiler to add multiple paths in your code so that your code can run on both lower- and higher-spec CPUs, thus avoiding the risk of getting an error message or program abort. This topic is covered later in this chapter in “Building Applications to Run on More Than One Type of CPU.”

# ## What Is Auto-Vectorization?

Auto-vectorization makes use of the SIMD (Single Instruction Multiple Data) instructions within the processor to speed up execution times. The original SIMD instructions, MMX (MultiMedia eXtensions), were written for special 64-bit registers resident within the processor. This has been superseded by the SSE (Streaming SIMD Extension), which was first introduced in 1999 and operated on 128-bit floating-point registers. Figure 4-4 shows the innovations in SIMD from then until the present date.

| 1999 | 2000 | 2004 | 2006 | 2007 | 2008 | 2009 | 2010/11 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SSE | SSE2 | SSE3 | SSSE3 | SSE4.1 | SSE4.2 | AES-NI | AVX |
| 70 instructions Single precision floating point vector Streaming operations | 144 instructions Double precision vector 8/16/32 64/128-bit vector integer | 13 instructions Complex data | 32 instructions Decode | 47 instructions Video Graphics Gaming blocks Advanced vector instructions | 8 instructions String/XML Text processing Packed compare CRC | 7 instructions Encryption decryption Key generation | 160 new instructions ~300 legacy SSE instructions Integer instructions 256-bit vector 3- and 4-operand instructions |

**FIGURE 4-4:** The SIMD timeline

SIMD instructions operate on multiple data elements in one instruction using the extra wide SIMD registers. The Intel compiler uses these SIMD instructions to apply auto-vectorization to loopy code. Consider the following code snippet:

```
#define MAX 1024
float x[MAX];
float y[MAX];
float z[MAX];
for(i = 0; i <= MAX; i++)
z[i] = x[i] + y[i];
```