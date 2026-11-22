
the SHA, the National Security Agency (NSA) shortly withdrew the publication. Then, in 1995, the NSA issued a revised version of the SHA that is commonly designated SHA-1. In the SHA-1 algorithm, a single bitwise rotation is introduced in the message schedule of its compression functions over SHA.

## 11.1 Basic Hash Function Concept

A hash function is a procedure that maps data of arbitrary length to data of a fixed length. The values returned by a hash function are often known as hash values, hash codes, hash sums, checksums, or simply hashes. Generally, a hash function compresses data to a fixed size, which could be considered a shortened reference to the original data. For compression, hash functions usually utilize a one-way function of number theory; hence, they are irreversible. Consequently, it is infeasible to reconstruct particular data when a hash value is known. Utilizing this basic concept, there are some hash algorithms that have been proposed: SHA, SHA-1, SHA-224, SHA-256, SHA-384, SHA-512, SHA-512/224, and SHA-512/256. Each algorithm is different from the others in terms of one or more parameters. Table 11.1 illustrates various parameters of different algorithms.

There are a couple of applications where these irreversible hash values are utilized. They are discussed in detail in the next section.

## 11.2 Applications

One realistic application of a hash function is a hash table in data structure. It is tedious to search particular data in a list linearly;

| ALGORITHM | MESSAGE SIZE, M_i (BITS) | BLOCK SIZE, B_i (BITS) | WORD SIZE, W_i (BITS) | MESSAGE DIGEST SIZE, D_i (BITS) |
|---|---|---|---|---|
| SHA-1 | <2^64 | 512 | 32 | 160 |
| SHA-224 | <2^64 | 512 | 32 | 224 |
| SHA-256 | <2^64 | 512 | 32 | 256 |
| SHA-384 | <2^128 | 1024 | 64 | 384 |
| SHA-512 | <2^128 | 1024 | 64 | 512 |
| SHA-512/224 | <2^128 | 1024 | 64 | 224 |
| SHA-512/256 | <2^128 | 1024 | 64 | 256 |

instead, a hash value could be computed utilizing the key part of the data to keep an indication of the entire data. Now, a single data comparison can be utilized to find out desired data, which accelerates the searching mechanism. Another application of the hash function is in cryptography, the science of encoding and protecting data. This is the application in which we are interested. A hash function can be utilized to check the integrity of a piece of data, and often a resultant hash value is affixed to the original data. After receiving the data at the destination, a receiver utilizes a similar hash function to create a hash value. Then, two hash values are compared to check the equality. If they are similar, the receiver can presume that the integrity is preserved in the data. If anyone changes the data, in that case two hash values cannot be similar. Hash functions are also utilized for authentication and verification.

## 11.3 Steps of SHA-1

The processing steps of the SHA-1 are discussed below.

### 11.3.1 Appending Original Message Lengths and Padding

Before starting to process the message, M, it is padded first so that its length becomes congruent to 448 modulo 512. If the message is already of the desired length, padding is still performed. Thus, the number of padding bits could range from 1 to 512 bits. The padding starts with 1 bit and is followed by the consecutive number of zeros. The last 64 bits are kept empty. These bits are utilized to store the length of the original message. These operations are illustrated in Figure 11.1.

![](img/648975ece79a6ebc960543c56941acb9_230_0.png)

Figure 11.1. Message format after padding and appending original message length.

### 11.3.2 Initialization

SHA-1 generates a 160-bit message digest that consists of five 32-bit words. Let us call those h0, h1, h2, h3, and h4. Before utilizing these words in the processing, they are initialized with the following values:

```
h0 = 0x67452301
h1 = 0xefcdab89
h2 = 0x98badcfe
h3 = 0x10325476
h4 = 0xc3d2e1f0
```

These values are stored according to big-endian format, which means that the most significant byte of a word is placed in the low-address byte position. These values change when they are passed through different rounds. There are 80 rounds in the SHA-1. After the last round, the value of h0|h1|h2|h3|h4 is considered the message digest of the entire message. Details of these rounds are discussed later in this chapter.

### 11.3.3 Message Processing

As mentioned previously, every message passes through 80 different rounds before generating the final message digest, which is shown in Figure 11.2. It can be observed from the figure that in every round, one word is passed, and from the message, M_n, only 16 words can be found. The rest of the words are generated using the following expression:

```
W'_i = W_{i-3} \oplus W_{i-8} \oplus W_{i-14} \oplus W_{i-16}
```

W'_i is then rotated 1 bit to the left to generate W_i. Along with a word, one constant, K_t, is passed to the i-th round. The value of K varies with rounds as follows:

- K_t = 0x5a827999 (0 <= t <= 19)
- K_t = 0x6ed9eba1 (20 <= t <= 39)
- K_t = 0x8f1bbcdc (40 <= t <= 59)
- K_t = 0xca62c1d6 (60 <= t <= 79)

![](img/648975ece79a6ebc960543c56941acb9_232_0.png)

Figure 11.2. Processing of a 512-bit block.

Every round acquires a 160-bit or 5-word buffer value from the previous round, except the initial one, which acquires this value from the initialization technique discussed in the previous subsection. All the operations involved in a round are depicted in Figure 11.3. Each round utilizes a function, $F$, which is calculated as follows:

- Assume,
- $A = h_{t-1, 1}$
- $B = h_{t-1, 2}$
- $C = h_{t-1, 3}$

![](img/648975ece79a6ebc960543c56941acb9_233_0.png)

Figure 11.3. Operations of a single round.

F = f(i, A, B, C) = (A \land B) \lor (\neg A \land C) \quad (0 <= i <= 19)
= A \oplus B \oplus C \quad (20 <= i <= 39)
= (A \land B) \lor (A \land C) \lor (B \land C) \quad (40 <= i <= 59)
= A \oplus B \oplus C \quad (60 <= i <= 79)

Again, a function could be defined by the following set of expressions:

h_{i,(1)} = h_{i-1,(0)}
h_{i,(2)} = LS_{30}(h_{i-1,(1)})
h_{i,(3)} = h_{i-1,(2)}
h_{i,(4)} = h_{i-1,(3)}
h_{i,(0)} = (((h_{i-1,(4)} \oplus F) \oplus LS_j(h_{i-1,(0)})) \oplus W_i) \oplus K_i

where LS_j is rotating j number of bits to the left and i is the round number.

### 11.3.4 Output

A 160-bit output is produced after completing all the rounds as follows:

H_i = sum(H_{i-1}, b_{79})

In this process, all the blocks are processed. The final 160-bit resultant output is considered the message digest. An example is given below to understand the SHA-1 in detail.

## 11.4 An Example

The following example demonstrates the procedures followed by the SHA-1 algorithm to generate a 160-bit message digest.

- 1. Let us assume that the message for which a user wants to find the message digest is: The quick fox jumps over the lazy dog,

- 2. Following is the bit-level representation of the above message:

```
01010100 01101000 01100101 00100000 01110100 01101000
0111010101010001 01100001 01101001 011011100100000
01100110 01101111 01111000 00100000 01100111 01101111
01100110 01101111 01111000 00100000 01100111 01101111
01101001 01110011 00100000 01101111 01110110 01100101
01110010 01110100 01101000 01100101 01101100 01100100
01101111 01100111 00100000 01100100 01101111 01100111
01011111 01101111 01101111 01101110 01100100 01100100
01101111 01100111
```

- 3. The message contains 304 bits. Therefore, it is necessary to pad the message so that its length becomes congruent to 448 modulo 512. Since the entered message is 304 bits long, 144 bits padding is necessary. The first bit is 1 and the remaining 143 bits are zeros. At the end, a 64-bit value appends that represents the original size of the message. For this specific example, we could find the following message after padding and appending the length of the original message:

```
01010100 01101000 01100101 00100000 01110100 01101000
0111010101010001 01100001 01101001 011011100100000
01100110 01101111 01111000 00100000 01100111 01101111
01100110 01101111 01111000 00100000 01100111 01101111
01101001 01110011 00100000 01101111 01110110 01100101
01110010 01110100 01101000 01100101 01101100 01100100
01101111 01100111 00100000 01100100 01101111 01100111
01011111 01101111 01101111 01101110 01100100 01100100
01101111 01100111
01000000 00000000 00000000 00000000 00000000 00000000
0000000000000000 00000000 00000000 00000000 00000000 00000000
00000000 00000000 00000000 00000000 00000000
0000000000000000 00000000 0000000000000000
```
