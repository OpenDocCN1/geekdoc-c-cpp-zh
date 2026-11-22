Remember, this will generate a self-signed certificate. This kind of certificate will not be trusted by web browsers (they will show a warning to users). For a production environment, you should consider getting a certificate from a trusted certificate authority.

# Adding self-signed certificate to trust store

To add a self-signed certificate to a client's trust store on Linux, you need to follow these steps:

+   1. Copy your certificate: You need to copy your `server.crt` file to the `/usr/local/share/ca-certificates/` directory on the client machine. You can do this using `scp`, `rsync`, or any other method you prefer. If you do not have access to `/usr/local/share/ca-certificates/`, you may need to use `sudo` or switch to the root user:

bash:

```
sudo cp server.crt /usr/local/share/ca-certificates/
```

Note that the certificate file must end with the `.crt` extension. The `update-ca-certificates` command will only recognize files that end with `.crt`.

+   2. Update the CA certificate store: Debian provides a command that automatically updates the CA certificate store. After you have copied the file, run the following command:

bash:

```
sudo update-ca-certificates
```

This command will automatically add the certificates to the `/etc/ssl/certs/` directory and rebuild the certificate cache.