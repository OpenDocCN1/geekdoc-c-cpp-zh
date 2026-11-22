

请记住，这将生成一个自签名证书。这种证书不会被 Web 浏览器信任（它们会向用户显示警告）。对于生产环境，您应该考虑从受信任的证书颁发机构获取证书。

## 将自签名证书添加到信任存储

要在 Linux 上将自签名证书添加到客户端的信任存储，您需要遵循以下步骤：

- 1. 复制您的证书：您需要将 `server.crt` 文件复制到客户端机器上的 `/usr/local/share/ca-certificates/` 目录。您可以使用 `scp`、`rsync` 或任何您偏好的其他方法来完成此操作。如果您无法访问 `/usr/local/share/ca-certificates/`，您可能需要使用 `sudo` 或切换到 root 用户：

bash:

```
sudo cp server.crt /usr/local/share/ca-certificates/
```

请注意，证书文件必须以 `.crt` 扩展名结尾。`update-ca-certificates` 命令只会识别以 `.crt` 结尾的文件。

- 2. 更新 CA 证书存储：Debian 提供一个命令，可自动更新 CA 证书存储。复制文件后，运行以下命令：

bash:

```
sudo update-ca-certificates
```

此命令将自动将证书添加到 `/etc/ssl/certs/` 目录并重建证书缓存。

- 3. 验证您的证书：您可以检查证书是否已正确添加：

bash:

```
ls /etc/ssl/certs/ | grep server
```

将 `server` 替换为您的证书文件名（不带 `.crt` 扩展名）。此命令应返回您的证书文件及其指向它的符号链接。

完成这些步骤后，您的自签名客户端证书位于客户端机器的信任存储中。现在，当客户端与您的服务器建立安全连接时，它将信任服务器的证书。

请记住，这仅适用于您添加了证书的特定客户端。其他客户端仍将拒绝服务器的证书，除非您也将其添加到它们的信任存储中。

## 从信任存储中删除自签名证书

如果您需要从信任存储中删除自签名证书，可以按照以下步骤操作：

- 1. 删除证书：从客户端机器上的 `/usr/local/share/ca-certificates/` 目录中删除 `server.crt` 文件：

bash:

```
sudo rm /usr/local/share/ca-certificates/server.crt
```

- 2. 更新 CA 证书存储：同样，Debian 提供一个命令，可自动更新 CA 证书存储。删除文件后，运行以下命令：

bash:

```
sudo update-ca-certificates --fresh
```

`--fresh` 选项将使 `update-ca-certificates` 从头重建证书存储。这将确保已删除的证书不会包含在存储中。

完成这些步骤后，您的自签名证书已从客户端机器的信任存储中删除。客户端将不再信任服务器的证书。

请记住，您需要在每个已将证书添加到其信任存储的客户端上执行此操作。

## 3.20.4 在使用 OpenSSL 的安全服务器中进行双向通信

基于我们之前的章节“在 C 中使用 OpenSSL 实现安全服务器”，本补充章节将指导您如何增强服务器功能以处理双向通信，即同时读取和写入客户端。我们已经为写入客户端奠定了基础；现在，我们将深入探讨如何使用 OpenSSL 库读取客户端消息。

### 从客户端读取消息

要从客户端读取数据，我们使用 OpenSSL 提供的 `SSL_read` 函数。该函数从已建立的 SSL/TLS 连接读取数据，这意味着它不仅读取数据，还在后台处理解密过程。

让我们扩展服务器代码中的主循环，以处理客户端消息的读取：

C:

```c
/* Handle connections */
while(1) {
struct sockaddr_in addr;
uint len = sizeof(addr);
SSL *ssl;

int client = accept(sock, (struct sockaddr*)&addr, &len);
if (client < 0) {
    perror("Unable to accept");
    exit(EXIT_FAILURE);
}

ssl = SSL_new(ctx);
SSL_set_fd(ssl, client);

if (SSL_accept(ssl) <= 0) {
    ERR_print_errors_fp(stderr);
} else {
    char buffer[1024];
    int bytes;
    do {
        memset(buffer, 0, sizeof(buffer));
        bytes = SSL_read(ssl, buffer, sizeof(buffer));
        if(bytes > 0) {
            printf("Message received: %s\n", buffer);
        }
    } while(bytes > 0);

    /* Existing code to write to the client */
    const char reply[] = "test\n";
    SSL_write(ssl, reply, strlen(reply));
}

SSL_shutdown(ssl);
SSL_free(ssl);
close(client);
}
```

在此块中，我们引入了一个缓冲区来存储传入数据，并引入了一个变量 `bytes` 来保存 `SSL_read` 操作的结果。如果 `SSL_read` 函数成功读取数据，我们将接收到的消息打印到控制台。

请记住，在实际应用中，您可能会更全面地处理传入数据。这可能涉及根据您实现的协议解析数据、处理潜在的读取错误，或使用非阻塞 I/O 或多线程来同时处理多个客户端。

### 向客户端写入消息回顾

在上一章中，我们已经介绍了如何向客户端写入消息。它使用 OpenSSL 库中的 `SSL_write` 函数执行。该函数不仅写入数据，还处理加密过程。以下是写入操作的简要回顾：

C:

```c
const char reply[] = "test\n";
SSL_write(ssl, reply, strlen(reply));
```

`SSL_write` 函数接受三个参数：SSL 指针、要发送的数据和数据长度。它将返回写入的字节数。如果发生错误，它将返回负值，在健壮的应用程序中应妥善处理。

本章旨在增强服务器实现以支持双向通信，使其能够读取来自客户端的消息，同时保持向客户端写入消息的能力。随着您在安全服务器开发方面的进步，请考虑探索改进服务器性能和安全性的方法。请记住，为客户端提供高质量服务涉及定期更新、强加密和良好的安全实践。

## 3.20 在内存中保护敏感数据

将密码和密钥等敏感数据存储在内存中可能会带来重大安全风险，尤其是当攻击者获得对您程序内存的访问权限时。本章概述了在 C 语言编程中尽量降低此风险的几种策略。

### 尽可能避免存储敏感数据

保护敏感数据最有效的方法是完全避免存储它。例如，在验证密码时，您可以对输入进行哈希处理并将其与存储的哈希进行比较，从而消除存储实际密码的需要。

此示例使用 OpenBSD 实现的 bcrypt，该实现在许多类 Unix 系统上可用。

C:

```c
#include <stdio.h>
#include <bcrypt.h>

// Function to hash a password and store the hash
void store_password_hash(const char *password, char *stored_hash) {
// Generate a salt. The '10' is the log2 of the number of rounds of hashing to apply
char salt[BCRYPT_HASHSIZE];
bcrypt_gensalt(10, salt);

// Generate the hash
bcrypt_hashpass(password, salt, stored_hash, BCRYPT_HASHSIZE);
}

// Function to check a password against a stored hash
int check_password(const char *password, const char *stored_hash) {
    char hash[BCRYPT_HASHSIZE];
    bcrypt_hashpass(password, stored_hash, hash, BCRYPT_HASHSIZE);

    // Compare the hashes
    if (strcmp(hash, stored_hash) == 0) {
        return 1; // Password is correct
    } else {
        return 0; // Password is incorrect
    }
}

int main() {
    char stored_hash[BCRYPT_HASHSIZE];

    // Store the hash of the password
    store_password_hash("my_password", stored_hash);

    // Check a correct password
    if (check_password("my_password", stored_hash)) {
        printf("Password is correct\n");
    } else {
        printf("Password is incorrect\n");
    }

    // Check an incorrect password
    if (check_password("wrong_password", stored_hash)) {
        printf("Password is correct\n");
    } else {
        printf("Password is incorrect\n");
    }

    return 0;
}
```

