+   Digital certificates are used to verify the identities of the communicating entities.

+   Secure hash functions, such as SHA and MD5, are used for message authentication code (MAC).

The SSL protocol provides the following features:

+   Cryptographic security — Using a symmetric key for session data-encryption, and a public key for authentication

+   Interoperability — Interpolates OS and programming languages

+   Extensibility — Adds new data-encryption protocols that are allowed within the SSL framework

+   Relative efficiency — Reduces computation and network activity by using caching techniques

Two entities communicating using SSL protocols must have a public-private key pair, optionally with digital certificates validating their respective public keys.

At the beginning of a session, the client and server exchange information to authenticate each other. This ritual of authentication is called the *handshake protocol*. During this handshake, a session ID, the compression method, and the cipher suite to be used are negotiated. If the certificates exist, then they are exchanged. Although certificates are optional, either the client or the server may refuse to continue with the connection and end the session in the absence of a certificate.

After receiving each other's public keys, a set of secret keys based on a randomly generated number is exchanged by encrypting them with each other's public keys. After this, the application data exchange can commence. The application data is encrypted using a secret key, and a signed hash of the data is sent to verify data integrity.

Microsoft implements the SSL client in the .NET Framework classes. However, the server-side SSL can be used by deploying your service through the IIS Web server.

The following code demonstrates a method for accessing a secured URL. It takes care of minor details, such as encoding:

```
```vb
' Cryptography/GetWeb.vb
Imports System
Imports System.IO
Imports System.Net
Imports System.Web

Public Class GetWeb
    Dim MaxContentLength As Integer = 16384 * 16k

    Public Shared Function QueryURI(ByVal url As String) As String
        Dim req As WebRequest = WebRequest.Create(url)
        Dim result As WebResponse = req.GetResponse()
        Dim receiveStream As Stream = req.GetResponseStream()
        Dim encode As Encoding = System.Text.Encoding.GetEncoding("utf-8")
        Dim sr As StreamReader = New StreamReader(receiveStream, enc)
        Dim response As String = sr.ReadToEnd()
        Return response
    End Function
End Class
```
```

Using this method from the ProVB_Security application allows you to retrieve the information associated with the selected Web page. In this case, you can pass the URL www.amazon.com to the method from the ButtonTest click event handler. The resulting display should be similar to what is shown in Figure 32-12.