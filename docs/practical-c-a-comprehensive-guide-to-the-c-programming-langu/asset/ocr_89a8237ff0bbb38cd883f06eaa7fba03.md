```
free_all:
BIO_free_all(bio_public);
BIO_free_all(bio_private);
RSA_free(r);
BN_free(bignum);

return (ret == 1) ? EXIT_SUCCESS : EXIT_FAILURE;
}

int main() {
return generate_key();
}
```

This program will generate a 2048-bit RSA key pair and write the keys to "private.pem" and "public.pem" files in PEM format. If something goes wrong, it will print an error message and return an error status.

When compiling this code, ensure you link against the OpenSSL library. For example, you could use `gcc myprog.c -o myprog -lcrypto` where "myprog.c" is the name of your C file.

Important Note: This code example is simplified for educational purposes and doesn't check for errors in some places where a real-world application would require. In actual implementations, more robust error checking and appropriate error handling are critical.