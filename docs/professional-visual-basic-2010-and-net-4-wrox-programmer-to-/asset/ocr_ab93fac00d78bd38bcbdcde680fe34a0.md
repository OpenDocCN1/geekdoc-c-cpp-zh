```
Public Shared Function Main() As String
    Dim fileUtil As FileUtil = New FileUtil
    Dim xKey As String = fileUtil.LoadString("dsa-key.xml")
    Dim fs As FileStream = File.OpenRead("..\..\FileUtil.vb")
    Dim data(fs.Length) As Byte
    fs.Read(data, 0, fs.Length)
    Dim xsign As DSACryptoServiceProvider
    xsign = fileUtil.LoadFileUtil.LoadSig("FileUtilSignature.txt")
    Dim xsa As DSACryptoServiceProvider = New DSACryptoServiceProvider
    xsa.FromXmlString(xkey)
    Dim verify As Boolean = xsa.VerifyData(data, xsign)
    Return String.Format("Signature Verification is {0}", verify)
End Function
End Class
```

During testing you may want to ensure that both of these methods are enabled at the same time. This will ensure that you are encrypting and decrypting with the same keys. When working correctly, your display should look similar to what is shown in Figure 32-10.

![](bbox=[0.55, 0.3, 0.9, 0.45])

There are many helper classes in the System.Security .Cryptography and System.Security .Cryptography .Xml namespaces. These classes provide numerous features to help deal with digital signatures and encryption. They also provide overlapping functionality, so there is more than one way of doing the same thing.

# X.509 Certificates

X.509 is a public key certificate exchange framework. A public key certificate is a digitally signed statement by the owner of a private key, trusted by the verifier (usually a certifying authority), that certifies the validity of the public key of another entity. This creates a trust relationship between two unknown entities. X.509 is an ISO standard specified by the document ISO/IEC 9594-8. X.509 certificates are also used in SSL (Secure Sockets Layer), which is covered in the next section.

Many certifying authority services are available over the Internet. VeriSign (www.verisign.com) is one of the most popular, and was founded by the RSA trio themselves. Other providers may cost less but if you intend to make your certificate public, you'll want to investigate if they are default providers within the Windows operating system. Alternatively, at the low-cost end, and during development, you can run your own Certificate Authority (CA) service over an intranet using Microsoft Certificate Services.

The Microsoft .NET Framework SDK also provides tools for generating certificates for testing purposes. The following command generates a test certificate:

```
makecert -n CN=ProvB test.cer
```

The certificate is with the code at the solution directory level.

Three classes dealing with X.509 certificates are provided in the .NET Framework in the namespace System.Security.Cryptography.X509Certificates. The following program loads and manipulates the certificate created earlier:

```
' CertLoad.vb
Imports System
Imports System.Security.Cryptography.X509Certificates
Public Class CertLoad
    Public Shared Sub Main(ByVal certFilePath As String, ByVal textbox As TextBox)
        Dim cert As X509Certificate = _
```