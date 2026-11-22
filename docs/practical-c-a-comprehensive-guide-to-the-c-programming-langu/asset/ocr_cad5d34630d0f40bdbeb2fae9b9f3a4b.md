```
```c
unsigned int hash_len;
EVP_MD_CTX *mdctx;

const EVP_MD* md = EVP_whirlpool();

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
```
```