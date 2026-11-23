```
Public Sub Main(ByVal CmdArgs() As String)
    Dim keyz As String = New StringBuilder
    Dim ivz As String = New StringBuilder
    keyz.Append("Dim b64Key() As Byte = {")
    ivz.Append(vbCrLf + " Dim b64IV() As Byte = { " + vbCrLf)
    Dim comma As String = ", " + vbCrLf
    Dim algo() As String = {"DES", "RC2", "Rijndael", "TripleDES"}
    For i As Integer = 0 To 3
        Dim sym As SymmetricAlgorithm = SymmetricAlgorithm.Create(algo(i))
        sa.GenerateIV()
        sa.GenerateKey()
        Dim Key As String
        Dim IV As String
        Key = Convert.ToBase64String(sa.Key)
        IV = Convert.ToBase64String(sa.IV)
        keyz.AppendFormat(vbTab + """" + Key + """" + comma)
        ivz.AppendFormat(vbTab + """" + IV + """" + comma)
        i += 1 Then comma = ", "
    Next
    keyz.Append("}")
    ivz.Append("}")
    Console.WriteLine(keyz.ToString())
    Console.WriteLine(ivz.ToString())
End Sub
End Class
```

The preceding program creates a random key and an initializing vector for each algorithm. The output from this can be copied into the SymEnc.vb program.

# PKCS

The Public Key Cryptographic System (PKCS) is a type of asymmetric key encryption. This system uses two keys, one private and the other public. The public key is widely distributed, whereas the private key is kept secret. One cannot derive or deduce the private key by knowing the public key, so the public key can be safely distributed.

The keys are different, yet complimentary. That is, if you encrypt data using the public key, then only the owner of the private key can decipher it, and vice versa. This forms the basis of PKCS encryption.

If the private key holder encrypts a piece of data using his or her private key, any person with access to the public key can decrypt it. The public key, as the name suggests, is available publicly. This property of the PKCS is exploited along with a hashing algorithm, such as SHA or MD5, to provide a verifiable digital signature process.

The abstract class System.Security.Cryptography.AsymmetricAlgorithm represents this concept in the .NET Framework. Four concrete implementations of this class are provided by default:

+   - DSACryptoServiceProvider, which extends the abstract class DSA
+   - ECDiffieHellmanCngCryptoServiceProvider, which extends the ECDiffieHellmanCng abstract class
+   - ECDsaCngCryptoServiceProvider, which extends the abstract class ECDsaCng
+   - RSACryptoServiceProvider, which extends the abstract class RSA

The Digital Signature Algorithm (DSA) was specified by the National Institute of Standards and Technology (NIST) in January 2000. The original DSA standard, however, was issued by NIST much earlier, in August 1991. DSA cannot be used for encryption and is good only for digital signature. Digital signature is discussed in more detail in the next section.