# 3.20.3 IMPLEMENTING A SECURE SERVER USING OPENSSL

This chapter will guide you through the process of implementing a secure server listening on port 443, with the help of OpenSSL library. It is assumed that you already have a server certificate and a private key at your disposal. If that is not the case, you can generate a self-signed certificate with OpenSSL's command-line tools. Let's begin with the full code listing:

```
#include <stdio.h>
#include <unistd.h>
#include <string.h>
#include <sys/socket.h>
#include <arpa/inet.h>
#include <openssl/ssl.h>
#include <openssl/err.h>

int create_socket(int port) {
    int s;
    struct sockaddr_in addr;

    addr.sin_family = AF_INET;
    addr.sin_port = htons(port);
    addr.sin_addr.s_addr = htonl(INADDR_ANY);
```