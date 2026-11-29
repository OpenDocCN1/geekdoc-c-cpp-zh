One small point involves the port used for the TCP/IP communication of TLS data. Since the TLS protocol begins with a TLS Handshake, and not with an HTTP request start line, different communication ports are used for the two types of communication. Whereas the default port for HTTP communication is 80, the default for TLS/SSL is 443. This port can be overridden just as the HTTP port can be overridden, by explicitly adding a port number after the host name in an https-scheme URL. So, for example, to access the root of a secure server on localhost at port 8443, you would use the URL

https://localhost:8443/

Tomcat supports the TLS 1.0 and earlier protocols. To enable the secure server Tomcat features, you must do two things:

+   1. Obtain and install a certificate.
+   2. Configure the server to listen for TLS connections on some port.

For test purposes, you can generate your own “self-signed” certificates using the keytool program distributed with Sun Java™ JDK™ development software. This program is located in the same directory as the javac and java programs. Assuming that this directory is included in your PATH environment variable, you can begin to create a self-signed certificate suitable for use with Tomcat 5.0 by entering the following at a command prompt:

```
keytool -genkey -alias tomcat -keyalg RSA
```

This says that you want to generate a self-signed certificate that can be referenced by the name tomcat and that the encryption/decryption keys generated for use with this certificate should be compatible with the RSA encryption/decryption algorithm (which is the algorithm Tomcat uses). You will be prompted to enter several pieces of information. Since this certificate is self-signed and will be used for test purposes only, for the most part, it does not matter what you enter. However, I suggest entering the fully qualified domain name of your machine when asked to enter your first and last name, as this will prevent a warning later when you try to use the certificate. Also, I suggest using the password changeit when asked, which will allow you to use defaults when you configure the server to use this certificate (but use this password for testing purposes only).

Configuring the server to listen for TLS connections simply involves adding a second Connector to a Service (by selecting Create New Connector from the Service’s Action drop-down menu). The Type field of the new Connector must be set to HTTPS. On the resulting Connector panel, make sure that the Secure field is set to True (since this is a secure connection), and fill in the port number (say 8443) to be used for this connection. Other fields can retain their default values if you run keytool with its defaults. After saving and Committing the changes made in order to create your new Connector, stop your server. If you have not already performed the WSDP 1.3 postinstallation tasks described in the appendix (Section A.4.2), do so at this time. Now restart your Tomcat server, close and reopen your browser, and then browse to https://localhost:8443 (modify this as appropriate for the host name and port number for your secure server). If you created a self-signed certificate,