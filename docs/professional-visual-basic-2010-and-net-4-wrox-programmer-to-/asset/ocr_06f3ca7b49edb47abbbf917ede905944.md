```
*Q1/IworaDTh3IXAQJUQSDVSDcYYuOpQm*
P:rSgY Shaf= 664IVs ( As String = ("onQX8hdHwEQ=, _
*rSgY Shaf=
*pD5qgNMFQZQm=*SKI\5I8A=*, _
*6jPfUb8FFd=*)
Public Shared Sub Main(ByVal textBox As TextBox, ByVal algoIndex As Integer,
ByVal inputFile As String, ByVal outputFile As String,
ByVal encryptionKey As Boolean)
Dim fin As FileStream = File.openRead(inputFile)
Dim fout As FileStream = File.openWrite(outputFile)
Dim sa As SymmetricAlgorithm = SymmetricAlgorithm.Create(algo(algoIndex))
sa.IV = Convert.FromBase64String(6b4IV(algoIndex))
sa.Key = Convert.FromBase64String(6b4Keys(algoIndex))
textBox.Text = " Key length: " & CType(sa.Key.Length, String) & Environment.NewLine
textBox.Text &= " Initial Vector length: " & CType(sa.IV.Length, String) & Environment.NewLine
textBox.Text &= " Block Size: " & CType(sa.BlockSize, String) & Environment.NewLine
textBox.Text &= " Padding: " & CType(sa.Padding, String) & Environment.NewLine
If (encryptFile) Then
Encrypt(sa, fin, fout)
Else
Decrypt(sa, fin, fout)
End If
End Sub
```

Code snippet from SyncEnc.vb

The parameters to Main provide the Textbox where the output will be displayed and the index from the array algo, which is the name of the algorithm to be used. It then looks for the input and output files, and finally a Boolean indicating whether the input should be encrypted or decrypted.

Within a code, the first action is to open the input and output files. The code then creates an instance of the selected algorithm and converts the initial vector and key strings for use by the algorithm. Symmetric algorithms essentially rely on two secret values: one called the keys the other, the initial vector, both of which are used to encrypt and decrypt the data. Both private values are required for either encryption or decryption.

The code then outputs some generic information related to the encryption being used and then checks which operation is required, executing the appropriate static method to encrypt or decrypt the file.

To encrypt, the code gets an instance of the ICryptoTransform interface by calling the CreateEncryptor method of the SymmetricAlgorithm class extender. The encryption itself is done in the following method:

```
Private Shared Sub Encrypt(ByVal sa As SymmetricAlgorithm, _
ByVal fin As Stream, _
ByVal fout As Stream) _
Dim cryptoTransform = sa.CreateEncryptor()
Dim buf() As Byte = New Byte(fin.Length() {})
Dim cs As CryptoStream = _
New CryptoStream(fout, trans, CryptoStreamMode.Write)
Dim len As Integer
Dim i As Integer
len = fin.Read(buf, 0, buf.Length)
While (len > 0)
cs.Write(buf, 0, len)
len = fin.Read(buf, 0, buf.Length)
End While
cs.Close()
```