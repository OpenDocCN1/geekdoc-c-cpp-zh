```
Dim pwd As String = Password.Get(context)

Dim inBuffer As Byte()
Dim outBuffer As Byte()

'the key is the input to the encryptor
'we can only decrypt using the same password
aes.Key = hash.ComputeHash(System.Text.Encoding.ASCII.GetBytes(pwd))
'Electronic Codebook format (each block is encrypted individually)
aes.Mode = CipherMode.ECB

Dim encryptor As ICryptoTransform = aes.CreateEncryptor
inBuffer = Encoding.ASCII.GetBytes(plaintext)

'here's the actual encryption
outBuffer = encryptor.TransformFinalBlock(inBuffer,
    0, inBuffer.Length)

'store the output in the current workflow context
'Base64 to avoid any high ASCII issues
Output.Set(context, Convert.ToBase64String(outBuffer))
End Sub
End Class
```

# Code snippet from CustomActivity

The encryption uses the AES encryption, although you could use any of the encryption methods in the System.Security.Cryptography namespace. You can see Chapter 34 for more details on the classes in this namespace, but the mechanics of using them are as follows:

+   1. Create an instance of one of the cryptography service providers.
+   2. Set the Key (and optionally IV, or initialization vector, properties) on the service provider. This is the value used to provide the encryption (i.e., the password).
+   3. Create an actual encryptor using the service provider.
+   4. Encrypt the text. Note that the encryption method (TransformFinalBlock) does not take a string, but an array of bytes, so you need to convert your input (and output).

Add another class (DecryptActivity) to the project. The code for the DecryptActivity is basically a mirror image of the EncryptActivity:

```
Imports System.Activities
Imports System.Security
Imports System.Security.Cryptography
Imports System.Text

Public Class DecryptActivity
    Inherits CodeActivity

    Public Property Input As InArgument(Of String)
    Public Property Password As InArgument(Of String)
    Public Property Output As OutArgument(Of String)

    Protected Overrides Sub Execute(ByVal context As CodeActivityContext)
        Dim aes As New AesCryptoServiceProvider
        Dim hash As New MD5CryptoServiceProvider

        'convert the input parameters from the current context
        Dim encryptedtext As String = Input.Get(context)
        Dim pwd As String = Password.Get(context)

        Dim inBuffer As Byte()
```