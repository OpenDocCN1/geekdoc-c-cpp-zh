```
// Generate a 256-bit key
unsigned char key[32];
if (RAND_bytes(key, sizeof(key)) != 1) {
    printf("Failed to generate random key.\n");
    return EXIT_FAILURE;
}

// Generate a random IV
unsigned char iv[16];
if (RAND_bytes(iv, sizeof(iv)) != 1) {
    printf("Failed to generate random IV.\n");
    return EXIT_FAILURE;
}

// Buffer for the ciphertext
unsigned char ciphertext[128];
int ciphertext_len;

// Create and initialise the context
EVP_CIPHER_CTX *ctx = EVP_CIPHER_CTX_new();
if (!ctx) {
    printf("Failed to create context.\n");
    return EXIT_FAILURE;
}

// Initialise the encryption operation
if (EVP_EncryptInit_ex(ctx, EVP_aes_256_cbc(), NULL, key, iv) != 1) {
    printf("Failed to initialise encryption.\n");
    EVP_CIPHER_CTX_free(ctx);
    return EXIT_FAILURE;
}

// Provide the message to be encrypted, and obtain the encrypted output
if (EVP_EncryptUpdate(ctx, ciphertext, &ciphertext_len, plaintext, strlen((char *)plaintext)) != 1)
{
    printf("Failed to encrypt.\n");
    EVP_CIPHER_CTX_free(ctx);
```