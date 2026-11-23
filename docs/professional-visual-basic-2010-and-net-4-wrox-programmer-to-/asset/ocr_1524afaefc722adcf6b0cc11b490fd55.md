MD5 was the de facto standard for hash digest computation, due to the popularity of RSA. The .NET Framework provides an implementation of this algorithm through the class MD5CryptoServiceProvider in the System.Security.Cryptography namespace. This class extends the MD5 abstract class, which in turn extends the abstract class HashAlgorithm. This class shares a common base class with SHA1, so the examples previously discussed can be easily replicated by updating the SHA1 source to reference the MD5CryptoServiceProvider instead of the SHA1 provider.

```
Dim md5 As MD5 = New MD5CryptoServiceProvider()
Dim hash() As Byte = md5.ComputeHash(fs)
```

# RIPEMD-160

Based on MD5, RIPEMD-160 started as a project in Europe called the RIPE (RACE Integrity Primitives Evaluation) project Message Digest in 1996. By 1997, the design of RIPEMD-160 was finalized. RIPEMD-160 is a 160-bit hash algorithm that is meant to be a replacement for MD4 and MD5.

The .NET Framework 2.0 introduced the RIPEMD160 class to work with this iteration of encryption techniques. As you should recognize from the preceding MD5 example, switching to this provider is also easily accomplished:

```
Dim myRIPEMD As New RIPEMD160Managed()
Dim hash() As Byte = myRIPEMD.ComputeHash(fs)
```

# Symmetric Key Encryption

Symmetric key encryption is widely used to encrypt data files using passwords. The simplest technique is to seed a random number using a password, and then encrypt the files with an XOR operation using this random number generator.

The .NET Framework provides an abstract base class SymmetricAlgorithm. Five concrete implementations of different symmetric key algorithms are provided by default:

+   AesCryptoServiceProvider (extends abstract class Aes)
+   DESCryptoServiceProvider (extends abstract class DES)
+   RC2CryptoServiceProvider (extends abstract class RC2)
+   RijndaelManaged (extends abstract class Rijndael)
+   TripleDESCryptoServiceProvider (extends abstract class TripleDES)

Let's explore the SymmetricAlgorithm design. As indicated by the following example code, two separate methods are provided to access encryption and decryption. You can run a copy of symmetric encryption using the sample code. Uncomment the following line of code in the ButtonTest_Click event handler in Form1.vb. An example of this call is shown below:

```
SymEnc.Main(TextBox1, 0, "", ..., SymEnc.vb", "DESEncrypted.txt", True)
```

![](bbox=[0.04, 0.69, 0.1, 0.74])

Here is code that encrypts and decrypts a file, given a secret key:

```
'SymEnc.vb
Imports System.Security.Cryptography
Imports System.IO
Imports System.Text
Imports System

Public Class SymEnc
    Private Shared algo() As String = {"DES", "RC2*", "Rijndael", "TripleDES*"}
    Private Shared b64keys() As String = {"YR32FC0G/g0+", ...}
    '*vct=n09WMuDE6lYwfmITQ=*, ...
    *PfNDWqx5Z1fS3UfJwq4XgK6Sqv18Wmy-2hBt6Aug=*, _
```