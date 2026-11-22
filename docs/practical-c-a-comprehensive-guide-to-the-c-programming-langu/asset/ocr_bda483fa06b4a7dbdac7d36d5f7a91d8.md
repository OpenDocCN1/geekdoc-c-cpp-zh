# 3.19.3.4 DECRYPTION

Decryption is the reverse process of encryption, converting the encoded message back into its original format.

# 3.19.3.4.1 Decryption of Symmetric Key Using RSA

In this chapter, we delve into the decryption process of a symmetric key that has been encrypted with a recipient's public key. For this, we will be using OpenSSL's RSA private key cryptography functions.

# Symmetric Key Decryption

The decryption process involves reading the encrypted key from a file, reading the recipient's private key, decrypting the symmetric key, and then printing the decrypted key.

C:

```
#include <stdio.h>
#include <openssl/rsa.h>
#include <openssl/pem.h>

int decrypt_symmetric_key() {
    // Read the encrypted key from a file
    FILE *in_file = fopen("encrypted_key.bin", "rb");
    if (!in_file) {
        printf("Failed to open input file.\n");
        return EXIT_FAILURE;
    }
}
```