# 3.20.4 BIDIRECTIONAL COMMUNICATION IN A SECURE SERVER USING OPENSSL

Building upon our previous chapter, "Implementing a Secure Server Using OpenSSL in C," this supplementary chapter will guide you on how to enhance our server's functionality to handle bidirectional communication, meaning both reading from and writing to the client. We've already laid the foundation for writing to the client; now, we will delve into how to read client messages using the OpenSSL library.

# Reading Messages from the Client

To read data from the client, we employ the `SSL_read` function provided by OpenSSL. This function reads data from an established SSL/TLS connection, which means it's not only reading data, but also handling the decryption process in the background.

Let's expand our main loop within the server code to handle the reading of client messages:

```
C:
/* Handle connections */
while(1) {
struct sockaddr_in addr;
uint len = sizeof(addr);
SSL *ssl;
```