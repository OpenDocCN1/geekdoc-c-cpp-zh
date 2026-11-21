
imgX = atoi(argv[6]);
imgY = atoi(argv[7]);
}
QImage *img = new QImage (imgX, imgY, QImage::Format_RGB32);
QTime t;
t.start();
int i = iterations;
double gpuOpsTime=0;
while (i--)
{
gpuOpsTime += hostFE (upperCornerX, upperCornerY, lowerCornerX,
lowerCornerY, img, imgX, imgY);
cout << "Time (ms) per iteration: " << t.elapsed()*1.0/iterations << " ms, GPU only: " << gpuOpsTime / iterations << endl;
img->save ("mandel.png", "PNG", 0);
return 0;
}

The program is called by supplying the upper-left and lower-right corner coordinates of the complex plane to be investigated as command-line parameters. For example:

```
$ ./mandelCUDA -0.75 0.131 -0.74 0.121
```

In order to support accurate evaluation of the three solutions, the call to hostFE() on line 29 is inside a while-loop that can be optionally run more than one time (if there is a fifth argument in the command-line, as per the condition on line 18) and report the average execution time by line 38. This feature was not utilized in our tests, as it leads to lower reported times, because the CUDA runtime is initialized only once.

Two more optional parameters can be used to specify the desired image resolution, which defaults to 4K.

The following settings were used for testing:

- Block size was fixed to 256 threads.
- Three different image resolutions were tested: HD, 4K, and 8K.
- Two regions of the plane were calculated:
  - One covering the whole Mandelbrot set, between corners (-1.5, 1.25) and (1, -1.25), identified as "Low detail".
  - One covering a small portion of the set, between corners (-0.75, 0.131) and (-0.74, 0.121), identified as "High detail". The first takes less time to calculate but features very diverse computing requirements per point/pixel, while the second takes more computational time but the differences in the number of iterations between points are less extreme.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_571_0.png)

![](img/3bb2d26f75394d1c5a3c31f11b290faf_571_1.png)

FIGURE 6.35 Average GPU execution duration for different CUDA implementations of the Mandelbrot set calculation on an RTX 2060 Super GPU.

- A total of 100 runs were performed for each test.
- For the third version we used a configuration assigning a 2 × 2 block of points per thread.

The results are shown in Fig. 6.35. Unsurprisingly, the first CUDA version is the one performing worse than every other across all test settings. Version 3 is the second worst, a fact which is easy to explain: assigning multiple points per thread has the undesirable effect of increasing the circumstances where warp threads diverge in their execution, leading to under-utilization of the SMs.

The best versions are V1 with unified memory and V2. The former is marginally better in higher resolutions, while the latter is ahead again by a narrow margin in HD. The reason comes down to the relative cost of the operations that the GPU is required to carry out. As can be seen in Fig. 6.36, version 3 utilizes the CUDA cores better by producing a slightly smaller kernel execution time. However, this is not

![](img/3bb2d26f75394d1c5a3c31f11b290faf_572_0.png)

enough to grant superiority to version 3. The different costs of the memory allocation and management calls (possibly affected by driver optimizations) are the ones that dictate the outcome.

The results demonstrate just how challenging CUDA program optimization can be: something that works for one situation does not work for another. This extends also to different devices, as new architectures can require a shift in the optimization approach. Proper testing of design alternatives is the recommended strategy.

## 6.15.2 Block cipher encryption

In this section we explore the use of CUDA and MPI for the encryption of large volumes of data on a cluster of GPU nodes, using the Advanced Encryption Standard (AES) algorithm.

encryption of digital information. Encryption is the process of encoding data in a way that prevents unauthorized users from accessing the data. Encryption algorithms are also known as *ciphers*. The original data are called *plaintext* and the encrypted output of a cipher is called *ciphertext*. Data can be restored to their original form by the reverse process, which is known as decryption.

Encryption and decryption typically need one or more keys, e.g., a pass phrase or a number, that are used in the transformation from plaintext to ciphertext and back. AES is a symmetric-key cipher, i.e., it uses the same key for both processes. The key should be obviously kept secret as it enables the decryption to take place.

AES (also known as the Rijndael cipher) is a block cipher, i.e., it operates on blocks of the plaintext that are 16 bytes long. The data to be encrypted have to be broken up into 16-byte-long pieces, before having AES operate independently on each piece. The key is a number that can be 128, 192, or 256 bits long. Each 16-byte block is treated as if arranged in a 4 x 4 matrix, and it is subjected to multiple rounds of repetitive manipulations. The number of rounds depends on the length of the encryption key, i.e., we have 10 rounds for a 128-bit key, 12 rounds for a 192-bit key, and 14 rounds for a 256-bit key. The 16-byte block is called the *state* of the cipher.

Each AES encryption round is a sequence of the following operations:

- **Key Expansion**: The encryption key is expanded, i.e., a bigger key is created, so that individual, disjoint parts of it can be used in the subsequent rounds.
- **First round applied to the state of the algorithm**:
  - **AddRoundKey**: Each byte of the state is combined with a part of the expanded key using bitwise XOR.
- **Second round to next-to-last rounds**:
  - **SubBytes**: A lookup table is used to replace each byte of the state with another value.
  - **ShiftRows**: Each row of the state is shifted a number of steps based on its location.
  - **MixColumns**: A linear transformation step that operates on the state's columns.
  - **AddRoundKey**: Same as above.
- **Final round (missing a MixColumns step)**:
  - **SubBytes**
  - **ShiftRows**
  - **AddRoundKey**

Fig. 6.37 displays how the four operations that constitute AES operate on the state. AES is covered thoroughly in a large number of online and printed documentation (Wikipedia's article at http://en.wikipedia.org/wiki/Advanced_Encryption_Standard is quite informative). In this section we only focus on the aspects which are relevant to the GPU deployment of the algorithm.

The AES operations can be sped up considerably by using lookup tables to perform them. The following are snippets of the AES reference implementation

![](img/3bb2d26f75394d1c5a3c31f11b290faf_574_0.png)

FIGURE 6.37 A demonstration of how the four elementary operations of AES modify the state of the algorithm. $S()$ is a substitution function, while $c()$ is a polynomial that is multiplied by each column of the state to produce a new column.

(https://embeddedsw.net/zip/Rijndael_Original.zip, last accessed in December 2021) that show how this is accomplished in C code. The KeyExpansion phase is implemented by the function:

```
int rijndaelSetupEncrypt(
    unsigned long *rk, // expanded key (OUT)
    const unsigned char *key, // original encryption key (IN)
    int keybits // size of original key (IN)
)
```

that is called once, before the encryption phase. The rounds of AddRoundKey, SubBytes, ShiftRows, etc., for each group of 16 bytes are performed by the function:

```
void rijndaelEncrypt(
    const unsigned long *rk, // pointer to the expanded key (IN)
    int nrounds, // number of rounds to perform (IN)
    const unsigned char plaintext[16], // original "state" (IN)
    unsigned char ciphertext[16] // final "state" storage (OUT)
)
```

A short sample of the AES reference implementation is shown below:

## Listing 6.50: A sample of the AES reference implementation.

```
// File : AES_MPI/Rijndael_Original/rijndael.c
typedef unsigned long u32;
typedef unsigned char u8;

static const u32 Te0[256] =
{ 0xc66363a5, 0xf87c7c84, 0xee777799, 0xf67b7b6d, ... };

static const u32 Te1[256] =
{ 0xa5c66363, 0x84f87c7c, 0x99ee7777, 0x6df67b7b, ... };

static const u32 Te2[256] =
{ 0x63a5c663, 0x7c84f87c, 0x7799ee77, 0x7b6df67b, ... };

static const u32 Te3[256] =
{ 0x6363a5c6, 0x7c7c84f8, 0x777799ee, 0x7b7b6df6, ... };

static const u32 Te4[256] =
{ 0x636363a5, 0x7c7c7c84, 0x77777799, 0x7b7b7b6d, ... };

...

#define GETU32(plaintext) (((u32)(plaintext)[0] << 24) ^ \
    ((u32)(plaintext)[1] << 16) ^ \
    ((u32)(plaintext)[2] << 8) ^ \
    ((u32)(plaintext)[3]))
```
