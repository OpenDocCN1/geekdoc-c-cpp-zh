
```c
uint32_t to_int32(const uint8_t *bytes);
void md5(uint8_t *initial_msg, size_t initial_len, uint8_t *digest);
// Constants are the integer part of the sines of integers (in radians) * 2^32.
const uint32_t k[64] = {
    0xd76aa478, 0xe8c7b756, 0x242070db, 0xc1bdceee,
    0xf57c0faf, 0x4787c62a, 0xa8304613, 0xfd469501,
    0x698098d8, 0x8b44f7af, 0xffff5bb1, 0x895cd7be,
    0x6b901122, 0xfd987193, 0xa679438e, 0x49b40821,
    0xf61e2562, 0xc040b340, 0x265e5a51, 0xe9b6c7aa,
    0xd62f105d, 0x02441453, 0xd8a1e681, 0xe7d3fbc8,
    0x21e1cde6, 0xc33707d6, 0xf4d50d87, 0x455a14ed,
    0xa9e3e905, 0xfcefa3f8, 0x676f02d9, 0x8d2a4c8a,
    0xfffa3942, 0x8771f681, 0x6d9d6122, 0xfde5380c,
    0xa4beea44, 0x4bdecfa9, 0xf6bb4b60, 0xbebfbc70,
    0x289b7ec6, 0xeaa127fa, 0xd4ef3085, 0x04881d05,
    0xd9d4d039, 0xe6db99e5, 0x1fa27cf8, 0xc4ac5665,
    0xf4292244, 0x432aff97, 0xab9423a7, 0xfc93a039,
    0x655b59c3, 0x8f0ccc92, 0xffeff47d, 0x85845dd1,
    0x6fa87e4f, 0xfe2ce6e0, 0xa3014314, 0x4e0811a1,
    0xf7537e82, 0xbd3af235, 0x2ad7d2bb, 0xeb86d391
};
// r specifies the per-round shift amounts
const uint32_t r[] = { 7, 12, 17, 22, 7, 12, 17, 22, 7, 12, 17, 22,
    5, 9, 14, 20, 5, 9, 14, 20, 5, 9, 14, 20, 5, 9, 14, 20,
    4, 11, 16, 23, 4, 11, 16, 23, 4, 11, 16, 23, 4, 11, 16, 23,
    6, 10, 15, 21, 6, 10, 15, 21, 6, 10, 15, 21
};
void to_bytes(uint32_t val, uint8_t *bytes) {
    bytes[0] = (uint8_t) val;
    bytes[1] = (uint8_t) (val >> 8);
    bytes[2] = (uint8_t) (val >> 16);
    bytes[3] = (uint8_t) (val >> 24);
}
uint32_t to_int32(const uint8_t *bytes) {
    return (uint32_t) bytes[0]
        | ((uint32_t) bytes[1] << 8)
        | ((uint32_t) bytes[2] << 16)
        | ((uint32_t) bytes[3] << 24);
}

void md5(uint8_t *initial_msg, size_t initial_len, uint8_t *digest) {
    // These vars will contain the hash
    uint32_t h0, h1, h2, h3;

    // Message (to prepare)
    uint8_t *msg = NULL;

    size_t new_len, offset;
    uint32_t w[16];
    uint32_t a, b, c, d, i, f, g, temp;

    // Initialize variables - simple count in nibbles:
    h0 = 0x67452301;
    h1 = 0xefcdab89;
    h2 = 0x98badcfe;
    h3 = 0x10325476;

    // Pre-processing:
    // append "1" bit to message
    // append "0" bits until message length in bits == 448 (mod 512)
    // append length mod (2^64) to message

    for (new_len = initial_len + 1; new_len % (512 / 8) != 448 / 8; new_len++)
        ;

    msg = (uint8_t *)malloc(new_len + 8);
    memcpy(msg, initial_msg, initial_len);
    msg[initial_len] = 0x80; // append the "1" bit; most significant bit is "first"
    for (offset = initial_len + 1; offset < new_len; offset++)
        msg[offset] = 0; // append "0" bits

    // append the len in bits at the end of the buffer.
    to_bytes(initial_len * 8, msg + new_len);
    // initial_len>>29 == initial_len*8>32, but avoids overflow.
    to_bytes(initial_len >> 29, msg + new_len + 4);

    // Process the message in successive 512-bit chunks:
    // for each 512-bit chunk of message:
    for (offset = 0; offset < new_len; offset += (512 / 8)) {
        // break chunk into sixteen 32-bit words w[j], 0 <= j <= 15
        for (i = 0; i < 16; i++)
            w[i] = to_int32(msg + offset + i * 4);

        // Initialize hash value for this chunk:
        a = h0;
        b = h1;
        c = h2;
        d = h3;

        // Main loop:
        for (i = 0; i < 64; i++) {
            if (i < 16) {
                f = (b & c) | ((~b) & d);
                g = i;
            } else if (i < 32) {
                f = (d & b) | ((~d) & c);
                g = (5 * i + 1) % 16;
            } else if (i < 48) {
                f = b ^ c ^ d;
                g = (3 * i + 5) % 16;
            } else if (i < 64) {
                f = c ^ (b | (~d));
                g = (7 * i) % 16;
            }

            temp = d;
            d = c;
            c = b;
            b = b + LEFTROTATE((a + f + k[i] + w[g]), r[i]);
            a = temp;
        }

        // Add this chunk's hash to result so far:
        h0 += a;
        h1 += b;
        h2 += c;
        h3 += d;
    }

    // cleanup
    free(msg);

    // var char digest[16] := h0 append h1 append h2 append h3 //(Output is in little-endian)
    uint8_t *p;

    p = (uint8_t *) &h0;
    memcpy(digest, p, sizeof(uint32_t));
    p = (uint8_t *) &h1;
    memcpy(digest + 4, p, sizeof(uint32_t));
    p = (uint8_t *) &h2;
    memcpy(digest + 8, p, sizeof(uint32_t));
    p = (uint8_t *) &h3;
    memcpy(digest + 12, p, sizeof(uint32_t));
} // end of md5 function

int main(int argc, char **argv) {
    FILE *file;
    uint8_t *buffer;
    uint8_t result[16];
    unsigned long fileLen;

    // Check for correct argument count
    if (argc != 2) {
        printf("Usage: %s filename\n", argv[0]);
        return 1;
    }

    // Open file
    file = fopen(argv[1], "rb");
    if (!file) {
        printf("Unable to open file %s", argv[1]);
        return 1;
    }

    // Get file length
    fseek(file, 0, SEEK_END);
    fileLen = ftell(file);
    fseek(file, 0, SEEK_SET);

    // Allocate memory
    buffer = (uint8_t *)malloc(fileLen + 1);
    if (!buffer) {
        fprintf(stderr, "Memory error!");
        fclose(file);
        return 1;
    }

    // Read file contents into buffer
    fread(buffer, fileLen, 1, file);
    fclose(file);

    // compute the hash
    md5(buffer, fileLen, result);

    // print it
    printf("Hash: ");
    for (int i = 0; i < 16; i++)
        printf("%02x", result[i]);
    printf("\n");
    free(buffer);
    return 0;
}
```

## 3.18.2.2 纯 C 语言中的 SHA256

安全哈希算法 2 (SHA-2) 是由国家安全局 (NSA) 设计，并于 2001 年由美国国家标准与技术研究院 (NIST) 发布的一组加密哈希函数。SHA-2 相较于其前身 SHA-1 有显著变化。SHA-2 家族包含六种哈希函数，其摘要长度分别为 224、256、384、512、512/224 和 512/256 位：SHA-224、SHA-256、SHA-384、SHA-512、SHA-512/224 和 SHA-512/256。

SHA-2 已在各种安全应用和协议中广泛采用，包括 TLS 和 SSL、PGP、SSH、IPsec 以及比特币。在 SHA-2 家族的所有函数中，SHA-256 是最常用的。它为大多数应用提供了足够的安全性，并且被某些标准和协议所要求。

然而，由于 SHA-2 与 SHA-1 共享相同的结构和数学运算，专家认为针对 SHA-1 结构的攻击最终可能导致针对 SHA-2 的攻击。

以下是实现示例：

C 语言：

```c
#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    uint32_t state[8];
    uint8_t buffer[64];
    size_t bufferLength;
    uint64_t bitLength[2]; // to support messages up to 2^128 - 1 bits
} SHA256_CTX;

const uint32_t k[64] = {
    0x428a2f98, 0x71374491, 0xb5c0fbcf, 0xe9b5dba5, 0x3956c25b, 0x59f111f1, 0x923f82a4, 0xab1c5ed5,
    0xd807aa98, 0x12835b01, 0x243185be, 0x550c7dc3, 0x72be5d74, 0x80deb1fe, 0x9bdc06a7, 0xc19bf174,
    0xe49b69c1, 0xefbe4786, 0x0fc19dc6, 0x240ca1cc, 0x2de92c6f, 0x4a7484aa, 0x5cb0a9dc, 0x76f988da,
    0x983e5152, 0xa831c66d, 0xb00327c8, 0xbf597fc7, 0xc6e00bf3, 0xd5a79147, 0x06ca6351, 0x14292967,
    0x27b70a85, 0x2e1b2138, 0x4d2c6dfc, 0x53380d13, 0x650a7354, 0x766a0abb, 0x81c2c92e, 0x92722c85,
    0xa2bfe8a1, 0xa81a664b, 0xc24b8b70, 0xc76c51a3, 0xd192e819, 0xd6990624, 0xf40e3585, 0x106aa070,
    0x19a4c116, 0x1e376c08, 0x2748774c, 0x34b0bcb5, 0x391c0cb3, 0x4ed8aa4a, 0x5b9cca4f, 0x682e6ff3,
    0x748f82ee, 0x78a5636f, 0x84c87814, 0x8cc70208, 0x90befffa, 0xa4506ceb, 0xbef9a3f7, 0xc67178f2
};

void sha256_transform(uint32_t state[8], const uint8_t data[64]) {
    uint32_t a, b, c, d, e, f, g, h, i, t1, t2, m[64];

    for (i = 0, a = 0; a < 16; ++a, i += 4)
        m[a] = (data[i] << 24) | (data[i + 1] << 16) | (data[i + 2] << 8) | (data[i + 3]);

    for (; a < 64; ++a)
        m[a] = (m[a - 16] + ((m[a - 15] >> 7 | m[a - 15] << 25) ^ (m[a - 15] >> 18 | m[a - 15] << 14) ^
        (m[a - 15] >> 3)) + m[a - 7] + ((m[a - 2] >> 17 | m[a - 2] << 15) ^ (m[a - 2] >> 19 | m[a - 2] << 13) ^
        (m[a - 2] >> 10)));

    a = state[0]; b = state[1]; c = state[2]; d = state[3];
    e = state[4]; f = state[5]; g = state[6]; h = state[7];

    for (i = 0; i < 64; ++i) {
        t1 = h + ((e >> 6 | e << 26) ^ (e >> 11 | e << 21) ^ (e >> 25 | e << 7)) + ((e & f) ^ (~e & g)) +
            k[i] + m[i];
        t2 = ((a >> 2 | a << 30) ^ (a >> 13 | a << 19) ^ (a >> 22 | a << 10)) + ((a & b) ^ (a & c) ^ (b & c));
        h = g; g = f; f = e; e = d + t1; d = c; c = b; b = a; a = t1 + t2;
    }
    state[0] += a; state[1] += b; state[2] += c; state[3] += d;
    state[4] += e; state[5] += f; state[6] += g; state[7] += h;
}

void sha256_init(SHA256_CTX *ctx) {
    ctx->state[0] = 0x6a09e667; ctx->state[1] = 0xbb67ae85; ctx->state[2] = 0x3c6ef372; ctx->state[3] = 0xa54ff53a;
    ctx->state[4] = 0x510e527f; ctx->state[5] = 0x9b05688c; ctx->state[6] = 0x1f83d9ab; ctx->state[7] = 0x5be0cd19;
    ctx->bufferLength = 0;
    ctx->bitLength[0] = 0;
    ctx->bitLength[1] = 0;
}

void sha256_update(SHA256_CTX *ctx, const void *data, size_t len) {
    ctx->bitLength[0] += len << 3;
    if (ctx->bitLength[0] < (len << 3))
        ctx->bitLength[1]++;
    ctx->bitLength[1] += len >> 29;
    for (; len--; ++data) {
        ctx->buffer[ctx->bufferLength++] = *(uint8_t *)data;
        if (ctx->bufferLength == 64) {
            sha256_transform(ctx->state, ctx->buffer);
            ctx->bufferLength = 0;
        }
    }
}

void sha256_final(uint8_t hash[32], SHA256_CTX *ctx) {
    ctx->buffer[ctx->bufferLength++] = 0x80; // Append '1' bit to message
```
