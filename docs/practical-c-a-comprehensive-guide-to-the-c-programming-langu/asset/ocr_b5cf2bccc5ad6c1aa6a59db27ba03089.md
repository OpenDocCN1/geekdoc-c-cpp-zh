The `--fresh` option will make `update-ca-certificates` to rebuild the certificate store from scratch. This will ensure that the removed certificate will not be included in the store.

After these steps, your self-signed certificate is removed from the trust store of the client machine. The client will no longer trust the server's certificate.

Remember, you need to do this operation on each client where you have added the certificate in their trust store.