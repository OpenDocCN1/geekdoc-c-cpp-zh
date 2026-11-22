

## 3.20 使用 SSL 和 TLS 进行安全通信

### 1. 了解安全连接

安全连接是网络中两点之间存在的通信链路。该连接通过加密得到保护，加密会将通过连接传输的信息打乱成一种只能使用正确解密密钥才能解码的格式。这防止了未经授权的第三方拦截和理解通信内容，从而确保数据的隐私性和完整性。

### 2. SSL（安全套接层）的作用

安全套接层（Secure Sockets Layer，简称 SSL）是一种加密协议，用于在计算机网络上提供通信安全。该协议采用非对称加密进行密钥交换，采用对称加密保持机密性，并采用消息认证码来维护消息完整性。

SSL 此前曾是安全连接所使用的标准协议。您可以轻松识别使用 SSL 的网站，因为它们的 URL 以 "https://" 开头，而不是标准的 "http://"。

### 3. 过渡到 TLS（传输层安全协议）

传输层安全协议（Transport Layer Security，TLS）是 SSL 的后继协议，是另一种用于建立安全互联网通信的加密协议。TLS 在服务器和客户端（如 Web 服务器和浏览器）之间，或服务器之间提供安全的数据传输。

与 SSL 类似，TLS 使用加密来打乱数据，确保其在传输过程中不会被修改或篡改。然而，TLS 提供的安全级别高于 SSL，并已成为安全 Web 通信的行业标准。

### 4. 安全握手的概念

安全握手构成了通信的初始部分，双方在此建立对话的条款。在 SSL/TLS 的上下文中，在传输任何数据之前会实现握手协议。该协议涉及多个步骤：

- 1. 客户端（如 Web 浏览器）向服务器发送“客户端问候”消息，指示其支持的 SSL/TLS 版本和加密套件，以及一个随机数。
- 2. 服务器以“服务器问候”消息进行响应，选择客户端和服务器都支持的最高级别的 SSL/TLS 和加密套件，并提供其自身的随机数。服务器还会发送其数字证书以供验证。
- 3. 客户端使用证书颁发机构验证服务器的数字证书，并发送使用服务器公钥加密的预主密钥。
- 4. 服务器和客户端都使用预主密钥和随机数计算共享密钥，称为主密钥。
- 5. 客户端发送使用主密钥加密的“完成”消息。
- 6. 服务器使用主密钥解密“完成”消息，并发送其自身使用主密钥加密的“完成”消息。
- 7. 客户端使用主密钥解密服务器的“完成”消息。如果此过程成功，握手即完成。

一旦握手成功完成，双方即已相互认证并就用于加密的共享密钥达成一致。因此，服务器和客户端之间随后传输的所有数据都使用此共享密钥加密，从而在整个通信过程中保持数据的机密性和安全性。

### 3.20.1 使用 OpenSSL 实现安全握手

在本章中，我们将探讨如何在 C 编程语言中使用 OpenSSL 库建立安全连接（也称为“安全握手”）。此过程是确保客户端和服务器之间安全数据通信的基础。

首先，让我们回顾一下使用服务器 "www.google.com" 作为示例来执行与服务器安全握手的 C 代码：

```c
#include <stdio.h>
#include <stdlib.h>
#include <openssl/ssl.h>
#include <openssl/err.h>
#include <openssl/x509v3.h>

void handleFailure() {
    ERR_print_errors_fp(stderr);
    exit(1);
}

int verify_callback(int preverify_ok, X509_STORE_CTX *ctx) {
    char buf[256];
    X509 *err_cert;
    int err, depth;

    err_cert = X509_STORE_CTX_get_current_cert(ctx);
    err = X509_STORE_CTX_get_error(ctx);
    depth = X509_STORE_CTX_get_error_depth(ctx);

    X509_NAME_oneline(X509_get_subject_name(err_cert), buf, 256);

    /* Catch a too long certificate chain */
    if (depth > 4) {
        preverify_ok = 0;
        err = X509_V_ERR_CERT_CHAIN_TOO_LONG;
        X509_STORE_CTX_set_error(ctx, err);
    }

    if (!preverify_ok) {
        printf("verify error:num=%d:%s\n", err,
            X509_verify_cert_error_string(err));
        printf("depth=%d:%s\n", depth, buf);
    }

    return preverify_ok;
}

int main() {
    const char *hostname = "www.google.com";
    const char *port = "443";

    // Initialize the OpenSSL library
    SSL_library_init();
    SSL_load_error_strings();

    // Create a new SSL context
    SSL_CTX *ssl_ctx = SSL_CTX_new(TLS_client_method());
    if (ssl_ctx == NULL) handleFailure();

    // Load the trusted CA certificates
    if (!SSL_CTX_load_verify_locations(ssl_ctx, "/etc/ssl/certs/ca-certificates.crt", NULL)) {
        handleFailure();
    }

    // Configure the context to verify the server's certificate
    SSL_CTX_set_verify(ssl_ctx, SSL_VERIFY_PEER, verify_callback);

    // Create a new SSL connection
    SSL *ssl_conn = SSL_new(ssl_ctx);
    if (ssl_conn == NULL) handleFailure();

    // Create a BIO object associated with the SSL object
    BIO *bio = BIO_new_ssl_connect(ssl_ctx);
    if (bio == NULL) {
        fprintf(stderr, "BIO_new_ssl_connect failed\n");
        handleFailure();
    }

    BIO_get_ssl(bio, &ssl_conn); // Get the SSL object from the BIO object

    // Set the SNI hostname
    if (!SSL_set_tlsext_host_name(ssl_conn, hostname)) {
        fprintf(stderr, "Hostname configuration failed\n");
        handleFailure();
    }

    // Set the hostname and port
    BIO_set_conn_hostname(bio, hostname);
    BIO_set_conn_port(bio, port);

    // Perform the SSL/TLS handshake
    if (BIO_do_connect(bio) <= 0) handleFailure();

    // Verify the server's certificate
    long verify_result = SSL_get_verify_result(ssl_conn);
    if (verify_result != X509_V_OK) {
        fprintf(stderr, "Certificate verification error: %ld\n", verify_result);
        handleFailure();
    }

    // Verify the server's hostname
    X509* cert = SSL_get_peer_certificate(ssl_conn);

    if (cert != NULL) {
        if (X509_check_host(cert, hostname, 0, 0, 0) != 1) {
            fprintf(stderr, "Hostname verification failed\n");
            handleFailure();
        }
        X509_free(cert);
    } else {
        fprintf(stderr, "No certificate was presented by the server\n");
        handleFailure();
    }

    printf("SSL connection using %s\n", SSL_get_cipher(ssl_conn));

    // Clean up
    BIO_free_all(bio);
    SSL_CTX_free(ssl_ctx);

    return 0;
}
```

- 此代码包含以下主要组件：
- 1. 库：程序首先包含必要的 OpenSSL 头文件，例如 `ssl.h`、`err.h` 和 `x509v3.h`。这些头文件允许程序分别使用 OpenSSL 的 SSL 和 X509 功能并处理错误。
- 2. 错误处理：`handleFailure()` 是定义用于处理程序中可能发生的任何错误的函数。它将错误打印到标准错误输出并终止程序。
- 3. 证书验证回调：`verify_callback()` 是握手过程中使用的函数。它在证书链验证的每个步骤中被调用，以允许应用程序处理验证失败或手动接受证书。
- 4. 主函数：`main()` 函数初始化 OpenSSL 库，创建新的 SSL 上下文，配置 SSL 上下文以验证服务器证书，建立 SSL 连接，验证服务器证书，验证服务器主机名，然后清理 SSL 上下文和连接。

总之，本章概述了使用 OpenSSL 库执行安全握手所需的 C 代码。理解和实现此类代码对于确保安全数据通信至关重要，而安全数据通信是现代互联网交互的基石。

