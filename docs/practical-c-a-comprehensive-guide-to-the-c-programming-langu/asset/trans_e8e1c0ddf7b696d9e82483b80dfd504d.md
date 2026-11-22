

```c
// If the current message length is such that there isn't enough room
// left in the buffer to store the 64-bit message length, we pad the
// current block with zeros, process it, and start a new block.
if (ctx->bufferLength > 56) { // Not enough room for length (8 bytes), fill it with zeros and process
    while (ctx->bufferLength < 64)
    {
        ctx->buffer[ctx->bufferLength++] = 0x00;
        sha256_transform(ctx->state, ctx->buffer);
        ctx->bufferLength = 0;
    }
}

while (ctx->bufferLength < 56) // Pad the rest of the block to leave 8 bytes at the end
    ctx->buffer[ctx->bufferLength++] = 0x00;

// Append message length in bits and process
for (uint8_t i = 0; i < 8; i++)
{
    ctx->buffer[63 - i] = ctx->bitLength[0] >> (i * 8);
    if (i < 2) // Only take the lower 16 bits of ctx->bitLength[1]
        ctx->buffer[55 - i] = ctx->bitLength[1] >> ((i + 6) * 8);
}

sha256_transform(ctx->state, ctx->buffer);

// Write the final hash
for (uint8_t i = 0; i < 8; i++) {
    hash[i * 4 + 0] = (uint8_t)(ctx->state[i] >> 24);
    hash[i * 4 + 1] = (uint8_t)(ctx->state[i] >> 16);
    hash[i * 4 + 2] = (uint8_t)(ctx->state[i] >> 8);
    hash[i * 4 + 3] = (uint8_t)ctx->state[i];
}

int main(int argc, char *argv[]) {
    if (argc < 2) {
        printf("Usage: %s <file>\n", argv[0]);
        return 1;
    }

    FILE *file = fopen(argv[1], "rb");
    if (!file) {
        perror("File opening failed");
        return EXIT_FAILURE;
    }

    // Initialize SHA-256 context
    SHA256_CTX ctx;
    sha256_init(&ctx);

    // Read the file and update the hash
    char buffer[1024];
    size_t bytesRead = 0;
    while ((bytesRead = fread(buffer, 1, sizeof(buffer), file)) > 0) {
        sha256_update(&ctx, buffer, bytesRead);
    }

    if (ferror(file)) {
        perror("File read failed");
        fclose(file);
        return EXIT_FAILURE;
    }

    fclose(file);

    // Compute the final hash and print it
    uint8_t hash[32];
    sha256_final(hash, &ctx);

    for (size_t i = 0; i < sizeof(hash); ++i) {
        printf("%02x", hash[i]);
    }

    putchar('\n');
    return 0;
}
```

## 3.18.2.3 将 OpenSSL 与 SHA-256 一起使用

在本章中，我们将使用 OpenSSL 库，它为文件哈希提供了一组丰富的功能。OpenSSL 支持多种哈希算法，如 MD5、SHA-1、SHA-256、SHA-512 等。我们将使用 SHA-256 进行演示。

如果您尚未安装 OpenSSL，请使用以下命令进行安装：

bash:

```
sudo apt-get install libssl-dev
```

下面是使用 OpenSSL 库对文件进行哈希的简单示例。

C:

```c
#include <stdio.h>
#include <openssl/sha.h>
#include <fcntl.h>
#include <unistd.h>

#define BUFFER_SIZE 1024

int hash_file(char *filepath) {
    unsigned char buffer[BUFFER_SIZE];
    unsigned char hash[SHA256_DIGEST_LENGTH];
    SHA256_CTX sha256;

    int file = open(filepath, O_RDONLY);
    if (file < 0) {
        perror("Failed to open file");
        return -1;
    }

    SHA256_Init(&sha256);
    ssize_t bytesRead;

    while ((bytesRead = read(file, buffer, BUFFER_SIZE)) > 0) {
        SHA256_Update(&sha256, buffer, bytesRead);
    }

    if (bytesRead < 0) {
        perror("Failed to read file");
        close(file);
        return -1;
    }

    SHA256_Final(hash, &sha256);
    close(file);

    // Print the hash in hexadecimal format
    for (int i = 0; i < SHA256_DIGEST_LENGTH; i++)
        printf("%02x", hash[i]);

    return 0;
}

int main(int argc, char **argv) {
    if (argc < 2) {
        printf("Usage: %s <file>\n", argv[0]);
        return -1;
    }

    hash_file(argv[1]);

    return 0;
}
```

让我们拆解这段代码，以了解每个部分：

- 1. 我们首先包含必要的头文件。OpenSSL 头文件 'openssl/sha.h' 是 SHA-256 算法所必需的。我们还包含 'fcntl.h' 头文件，用于文件处理函数和宏。

- 2. 我们将 `BUFFER_SIZE` 定义为 1024。该值用于分块读取文件，在处理无法一次性加载到内存中的大文件时至关重要。

- 3. `hash_file` 函数是文件哈希操作所在的位置。我们首先使用 `open` 函数以只读模式打开文件。如果文件不存在或无法打开，函数将返回 -1 并打印错误消息。

- 4. 然后我们使用 `SHA256_Init` 初始化 SHA-256 上下文。这为哈希操作做好上下文准备。

- 5. 我们开始使用 `read` 函数循环分块读取文件。`read` 函数返回读取的字节数，我们将其存储在 `bytesRead` 中。

- 6. 对于读取的每个数据块，我们使用 `SHA256_Update` 更新 SHA-256 上下文。该函数对输入数据进行哈希处理，并将其添加到上下文中的现有哈希值。

- 7. 如果遇到读取错误，我们将打印错误消息，关闭文件，并返回 -1。

- 8. 所有数据读取并哈希处理后，我们使用 `SHA256_Final` 完成哈希计算。该函数处理最后一个数据块，执行必要的填充，并计算最终哈希值。

- 9. 然后我们以十六进制格式打印哈希值。这是查看哈希值的常见格式。

- 10. 在 `main` 中，我们检查命令行是否提供了文件名。如果没有，我们将打印用法消息并返回 -1。

- 11. 如果提供了文件名，我们将调用 `hash_file` 对文件进行哈希处理。

这段代码通过分小块读取大文件来处理它们，并使用 OpenSSL 创建整个文件的哈希值。

## 3.18.2.4 将 OpenSSL 与 SHA3-256 一起使用

在本章中，我们将讨论使用 OpenSSL 库提供的 SHA3-256 算法对大文件进行哈希处理。SHA3-256 是安全哈希算法 3（SHA-3）家族的一员，与旧版本相比提供了更高级别的安全性。

安装 OpenSSL 的步骤与上一章中概述的相同：

bash:

```
sudo apt-get install libssl-dev
```

使用 SHA3-256 对大文件进行哈希处理的代码与前面的示例类似，但我们需要分别将 `SHA256_CTX`、`SHA256_Init`、`SHA256_Update` 和 `SHA256_Final` 替换为 `EVP_MD_CTX`、`EVP_DigestInit`、`EVP_DigestUpdate` 和 `EVP_DigestFinal_ex`：

C:

```c
#include <stdio.h>
#include <openssl/evp.h>
#include <fcntl.h>
#include <unistd.h>
#define BUFFER_SIZE 1024

int hash_file(char *filepath) {
    unsigned char buffer[BUFFER_SIZE];
    unsigned char hash[EVP_MAX_MD_SIZE];
    unsigned int hash_len;
    EVP_MD_CTX *mdctx;

    const EVP_MD* md = EVP_sha3_256();

    int file = open(filepath, O_RDONLY);
    if (file < 0) {
        perror("Failed to open file");
        return -1;
    }

    if((mdctx = EVP_MD_CTX_new()) == NULL) {
        perror("Failed to create a new EVP_MD_CTX");
        return -1;
    }

    EVP_DigestInit(mdctx, md);
    ssize_t bytesRead;

    while ((bytesRead = read(file, buffer, BUFFER_SIZE)) > 0) {
        EVP_DigestUpdate(mdctx, buffer, bytesRead);
    }

    if (bytesRead < 0) {
        perror("Failed to read file");
        close(file);
        return -1;
    }

    EVP_DigestFinal_ex(mdctx, hash, &hash_len);
    EVP_MD_CTX_free(mdctx);
    close(file);

    // Print the hash in hexadecimal format
    for (int i = 0; i < hash_len; i++)
        printf("%02x", hash[i]);

    return 0;
}

int main(int argc, char **argv) {
    if (argc < 2) {
        printf("Usage: %s <file>\n", argv[0]);
        return -1;
    }

    hash_file(argv[1]);

    return 0;
}
```

- 让我们解释与前面代码的变化：
- 1. 我们包含 `openssl/evp.h` 而不是 `openssl/sha.h`。EVP 是 OpenSSL 的高级加密函数接口。它为包括 SHA3 在内的各种算法提供了一致的接口。

- 2. 我们将 `SHA256_CTX` 替换为 `EVP_MD_CTX`。这是 OpenSSL 高级哈希函数的上下文结构体。

- 3. 我们使用 `EVP_sha3_256()` 获取 SHA3-256 的 `EVP_MD` 结构体。该结构体包含 EVP 函数所需的函数指针和其他信息。

- 4. 我们将 `SHA256_Init` 替换为 `EVP_DigestInit`。`EVP_DigestInit` 函数将 `mdctx` 设置为使用哈希/摘要方法 `md`。

- 5. 我们将 `SHA256_Update` 替换为 `EVP_DigestUpdate`。该函数对 `buffer` 中的 `bytesRead` 字节数据进行哈希处理，并将其添加到 `mdctx`。

- 6. 我们将 `SHA256_Final` 替换为 `EVP_DigestFinal_ex`。该函数从 `mdctx` 检索摘要值并将其存储在 `hash` 中。

- 7. 我们还添加了 `EVP_MD_CTX_new` 和 `EVP_MD_CTX_free` 来分配和释放上下文 `mdctx`。

