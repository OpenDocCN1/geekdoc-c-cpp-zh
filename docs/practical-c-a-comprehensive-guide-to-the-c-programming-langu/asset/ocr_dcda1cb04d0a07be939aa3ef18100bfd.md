```
#include <openssl/rsa.h>
#include <openssl/pem.h>

int generate_key() {
    int ret = 0;
    RSA *r = NULL;
    BIGNUM *bignum = NULL;
    BIO *bio_public = NULL, *bio_private = NULL;

    // Create a big number object.
    bignum = BN_new();
    ret = BN_set_word(bignum, RSA_F4); // RSA_F4 is a public exponent.

    // Generate the RSA key pair.
    r = RSA_new();
    ret = RSA_generate_key_ex(r, 2048, bignum, NULL);
    if(ret != 1) {
        printf("Failed to generate key pair.\n");
        goto free_all;
    }

    // Write the private key to a file.
    bio_private = BIO_new_file("private.pem", "w+");
    ret = PEM_write_bio_RSAPrivateKey(bio_private, r, NULL, NULL, 0, NULL, NULL);
    if(ret != 1) {
        printf("Failed to write private key to a file.\n");
        goto free_all;
    }

    // Write the public key to a file.
    bio_public = BIO_new_file("public.pem", "w+");
    ret = PEM_write_bio_RSA_PUBKEY(bio_public, r);
    if(ret != 1) {
        printf("Failed to write public key to a file.\n");
        goto free_all;
    }
}
```